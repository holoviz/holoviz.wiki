# Website Versioning

We have opted for a custom infrastructure (AWS-based) to version the HoloViz websites (e.g., instead of readthedocs) to be as flexible as possible. This document describes the whole procedure.

## Preparation

### S3 Bucket

1. Create a bucket with a name (if it does not exist already)
   - The name **MUST** be the site base URL, such as `hvplot.holoviz.org`, `holoviews.org` (The `redirect-docs` lambda relies on it!).
   - Create it in the region `us-east-1`, like the other buckets.
1. Update bucket permissions: Update the `Bucket policy` and `Cross-origin resource sharing (CORS)` in the `permissions`.
<img width="1000" height="476" alt="image" src="https://github.com/user-attachments/assets/4cd13a6a-5036-4503-9ad9-3154feaaf4c2" />

These changes are based on the original settings of the holoviews.org bucket (which was set up way before we started to version our websites) and the settings of docs.bokeh.org. They can be found below. Note that they can be outdated as this document is not directly synced with the configuration set up in AWS (please update this document when needed).

<details><summary>Bucket Policy</summary>

```json
{
	"Version": "2008-10-17",
	"Id": "Policy1397632521960",
	"Statement": [
    	{
        	"Effect": "Allow",
        	"Principal": {"AWS": "*"},
        	"Action": [
            	"s3:GetObject",
            	"s3:DeleteObject"
        	],
        	"Resource": "arn:aws:s3:::hvplot.holoviz.org/*"
    	},
    	{
        	"Effect": "Allow",
        	"Principal": {"AWS": "*"},
        	"Action": "s3:ListBucket",
        	"Resource": "arn:aws:s3:::hvplot.holoviz.org",
        	"Condition": {}
    	}
	]
}
```
</details>

<details><summary>CORS</summary>

```json
[
	{
    	"AllowedHeaders": [],
    	"AllowedMethods": ["GET"],
    	"AllowedOrigins": ["*"],
    	"ExposeHeaders": []
	}
]
```
</details>

### CloudFront

1. Create a new CloudFront Distribution (if it does not already exist)
1. Add SSL Certificate

   We have created a certificate `*.holoviz.org` in AWS Certificate Manager (ACM) that can be reused for all the sites that are hosted on a holoviz subdomain (hvplot, panel, etc.).

   <img width="1296" height="199" alt="image" src="https://github.com/user-attachments/assets/19feb7c0-4356-4a74-b120-7fb0acc115ec" />

   So in the newly created CloudFront distribution, select this certificate `*.holoviz.org`.
1. Update Origins to point to s3

   <img width="1026" height="582" alt="image" src="https://github.com/user-attachments/assets/257e0f1e-0492-4d2e-8bbf-ea622c3bac79" />
1. Update behaviors

   Ensure the behaviors created are in the following order.
   <img width="876" height="318" alt="image" src="https://github.com/user-attachments/assets/5778c573-f1f0-4c32-a442-81eae0040cac" />

   *Update the Default Behavior*
   <img width="1053" height="522" alt="image" src="https://github.com/user-attachments/assets/ccfaea38-677a-4f19-b428-4e9aad1fd46d" />

   Redirect HTTP to HTTPS (need to have Route53 setup first. TODO: really???)

   <img width="374" height="102" alt="image" src="https://github.com/user-attachments/assets/b9acb569-b0d1-4cb1-aa94-78689753f21f" />

   Add the Lambda function `redirect-docs` to enable all sorts of redirects (e.g., `/` to `/en/docs/latest/, pretty URLs, `folder` to `folder/index.html`, etc.)
   
   <img width="985" height="157" alt="image" src="https://github.com/user-attachments/assets/e6f4c66d-bb16-40b7-b09e-0e58d5bfab4f" />

   *Add custom behaviors for static top-level files to disable the Lambda Edge Function*
   Same config for each one of them.

   <img width="781" height="567" alt="image" src="https://github.com/user-attachments/assets/d38017f9-5933-4117-9201-854ae8e63945" />

1. Update Error Pages

   <img width="818" height="166" alt="image" src="https://github.com/user-attachments/assets/e9af3f26-1604-4e4e-b527-2db6e93244ca" />
   <img width="814" height="873" alt="image" src="https://github.com/user-attachments/assets/d20fbd7e-7e4f-4f7f-9db2-e9c1bbb0e90b" />

*Note*:

- We must invalidate the cache when we publish the docs so a user will see the newest page. An example of this is the following command:
`aws cloudfront create-invalidation --distribution-id {CLOUDFRONT_ID} --paths "/en/docs/latest*" "/en/docs/{VERSION}*"`. The cache is automatically invalidated when the GitHub `docs-publish` workflow (from [holoviz_tasks](https://github.com/holoviz-dev/holoviz_tasks)) runs. To enable this, we have added the following permission to the IAM Github account to be able to invalidate it from the CI.
   <detail><summary>Permission invalidation</summary>

```json
{
  "Sid": "Statement1",
  "Effect": "Allow",
  "Action": [
    "cloudfront:CreateInvalidation"
  ],
  "Resource": [
    "*"
  ]
}
```
   </detail>



