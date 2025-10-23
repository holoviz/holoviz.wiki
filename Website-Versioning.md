# Website Versioning

We have opted for a custom infrastructure (AWS-based) to version the HoloViz websites (e.g., instead of readthedocs) to be as flexible as possible. This document describes the whole procedure.

## AWS Preparation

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
            "Principal": {
                "AWS": "*"
            },
            "Action": [
                "s3:GetObject",
                "s3:DeleteObject",
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::hvplot.holoviz.org/*"
        },
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "*"
            },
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
        "AllowedMethods": [
            "GET"
        ],
        "AllowedOrigins": [
            "*"
        ],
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

   Add the Lambda function `redirect-docs` to enable all sorts of redirects (e.g., `/` to `/en/docs/latest/`, pretty URLs, `folder` to `folder/index.html`, etc.)
   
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

<details><summary>Permission invalidation</summary>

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
</details>

- The `redirect-docs` Javascript Lambda function has been created based on the Lambda shared by Bokeh maintainers. It has been extended in various ways, in particular to avoid breaking links that were supported by Github Pages. To that end, we have had to create a Python Lambda `site-directory-manifest` that is invoked by the `docs-publish` workflow. This Lambda parses the bucket to generate a list of directories that is saved as a JSON file called `site_directory_manifest.json` at the bucket root. The `redirect-docs` Lambda will need to read this file for certain paths to figure out how to redirect appropriately. We had to allow the Github user on IAM to invoke the `site-directory-manifest` Lambda function.


<details><summary>redirect-docs Javascript Lambda</summary>

```js
"use strict";

import https from "https";

const noRedirect = new Set(["/robots.txt", "/switcher.json", "/sitemap.xml"]);

let directoryManifest = null;
let lastFetch = 0;
const TTL = 3600000; // 1 hour

const fetchManifest = (domain) =>
  new Promise((resolve, reject) => {
    const now = Date.now();
    if (directoryManifest && now - lastFetch < TTL) {
      return resolve(directoryManifest);
    }

    if (domain == "d143q6f9lgtjhm.cloudfront.net") {
        domain = "hvplot.holoviz.org";
    }
    const url = `https://s3.amazonaws.com/${domain}/site_directory_manifest.json`;

    https.get(url, (res) => {
      let data = "";
      res.on("data", (chunk) => (data += chunk));
      res.on("end", () => {
        try {
          directoryManifest = new Set(JSON.parse(data));
          lastFetch = Date.now();
          resolve(directoryManifest);
        } catch (err) {
          reject(err);
        }
      });
    }).on("error", reject);
  });

// Common file extensions organized by category
const fileExtensions = new Set([
  // Web assets
  '.html', '.htm', '.xhtml', '.xml',
  '.css', '.scss', '.sass', '.less',
  '.js', '.mjs', '.jsx', '.ts', '.tsx',
  '.json', '.jsonld', '.geojson',
  '.map',  // source maps
  '.inv',  // objects.inv
  
  // Images
  '.jpg', '.jpeg', '.png', '.gif', '.webp', '.avif',
  '.svg', '.ico', '.bmp', '.tiff', '.tif',
  
  // Fonts
  '.woff', '.woff2', '.ttf', '.otf', '.eot',
  
  // Documents
  '.pdf', '.doc', '.docx', '.xls', '.xlsx',
  '.ppt', '.pptx', '.odt', '.ods', '.odp',
  '.txt', '.rtf', '.tex', '.latex',
  
  // Media
  '.mp3', '.mp4', '.wav', '.ogg', '.webm',
  '.avi', '.mov', '.wmv', '.flv', '.mkv',
  '.m4a', '.m4v', '.flac', '.aac',
  
  // Archives
  '.zip', '.tar', '.gz', '.bz2', '.7z',
  '.rar', '.tgz', '.xz',
  
  // Data files
  '.csv', '.tsv', '.sql', '.db', '.sqlite',
  
  // Code/Config
  '.yaml', '.yml', '.toml', '.ini', '.conf',
  '.sh', '.bash', '.zsh', '.fish',
  '.py', '.rb', '.php', '.java', '.c', '.cpp',
  '.rs', '.go', '.swift', '.kt',
  '.md', '.markdown', '.rst', '.asciidoc',
  '.ipynb',
  
  // Other
  '.log', '.bak', '.tmp', '.cache',
  '.sig', '.asc', '.gpg',
  '.torrent', '.rss', '.atom'
  ]);

const isFile = (uri) => {
  // Extract the path without query string or fragment
  const path = uri.split('?')[0].split('#')[0];
  
  // Get the last part after the final slash
  const lastSegment = path.substring(path.lastIndexOf('/') + 1);
  
  // Check if it has an extension from our set
  const lastDotIndex = lastSegment.lastIndexOf('.');
  if (lastDotIndex === -1) return false;
  
  const extension = lastSegment.substring(lastDotIndex).toLowerCase();
  return fileExtensions.has(extension);
};

export async function handler (event, context, callback) {
  const request = event.Records[0].cf.request;
  const uri = request.uri;
  
  // Extract domain from Host header
  const domain = request.headers.host[0].value;

  if (noRedirect.has(uri)) {
    return callback(null, request);
  }

  // Redirect index requests to canonical version
  // Handle /index.html
  if (
    uri === "" ||
    uri === "/" ||
    uri === "/index.html" ||
    uri === "/docs" ||
    uri === "/docs/" ||
    uri === "/en/docs" ||
    uri === "/en/docs/"
  ) {
    return callback(null, {
      body: "",
      status: "301",
      statusDescription: "Moved Permanently",
      headers: {
        location: [{ key: "Location", value: "/en/docs/latest/" }],
      },
    });
  }

  let new_uri = uri;

  if (!uri.startsWith("/en")) {
    new_uri = `/en/docs/latest${uri}`
    // No special handling needed for a file
    if (isFile(new_uri)) {
      ;
    }
    // Handle directory paths (ending with /)
    else if (new_uri.endsWith("/")) {
      new_uri = new_uri + "index.html";
    }
    // Handle directory paths (not ending with /), falling back to pretty URL
    else {
      let manifest;
      try {
        manifest = await fetchManifest(domain);
      } catch (err) {
        console.error("Failed to fetch directory manifest", err);
      }

      // Known directory but doesn't end in slash => redirect
      if (manifest && manifest.has(new_uri)) {
        const redirectUrl = request.querystring 
          ? `${new_uri}/?${request.querystring}`
          : `${new_uri}/`;
        return callback(null, {
          body: "",
          status: "301",
          statusDescription: "Moved Permanently",
          headers: {
            location: [{ key: "Location", value: redirectUrl }],
          },
        });
      }

      // Not a directory, no extension => pretty URL
      new_uri = new_uri + ".html";
    }

    new_uri = request.querystring
      ? `${new_uri}?${request.querystring}`
      : `${new_uri}`;

    return callback(null, {
      body: "",
      status: "301",
      statusDescription: "Moved Permanently",
      headers: {
        location: [{ key: "Location", value: new_uri }],
      },
    });
  }

  // No special handling needed for a file
  if (isFile(uri)) {
    ;
  }
  // Handle directory paths (ending with /)
  else if (new_uri.endsWith("/")) {
   request.uri = uri + "index.html";
  }
  // Handle directory paths (not ending with /), falling back to pretty URL
  else {
    let manifest;
    try {
      manifest = await fetchManifest(domain);
    } catch (err) {
      console.error("Failed to fetch directory manifest", err);
    }

    // Known directory but doesn't end in slash => redirect
    if (manifest && manifest.has(uri)) {
      const redirectUrl = request.querystring 
        ? `${uri}/?${request.querystring}`
        : `${uri}/`;
      return callback(null, {
        body: "",
        status: "301",
        statusDescription: "Moved Permanently",
        headers: {
          location: [{ key: "Location", value: redirectUrl }],
        },
      });
    }

    // Not a directory, no extension => pretty URL
    request.uri = uri + ".html";
  }

  return callback(null, request);
};
```
</details>

<details><summary>site-directory-manifest Python Lambda</summary>

```python
"""
Traverse a bucket to list all the directories it contains, except those ignored.
Assume a structure as `/en/docs/(dev|latest|x.x.x)/...`.
Save the output as a JSON file at the root of the traversed bucket.

Used by the redirect-docs Lambda Edge to redirect links to directories
without a trailing slash. I.e, `/en/docs/latest/user_guide` to `/en/docs/latest/user_guide/`.
"""

import boto3
import json

IGNORED_DOCS_FOLDERS = {"_static", ".doctrees", "_images", "_sources", "_sphinx_design_static"}
MANIFEST_KEY = 'site_directory_manifest.json'


def lambda_handler(event, context):
    bucket_name = event.get('bucket')
    if not bucket_name:
        raise ValueError("Bucket name not provided in the event")
    try:
        list_s3_directories(bucket_name)
    except Exception as e:
        return {
            'statusCode': 500,
            'body': str(e)
        }
    return {
        'statusCode': 200,
        'body': f"Directory list saved to s3://{bucket_name}/{MANIFEST_KEY}"
    }


def list_s3_directories(bucket_name):
    s3 = boto3.client('s3')
    paginator = s3.get_paginator('list_objects_v2')
    prefixes = set()

    for page in paginator.paginate(Bucket=bucket_name):
        for obj in page.get('Contents', []):
            key = obj['Key']
            parts = key.strip('/').split('/')
            if len(parts) >= 4 and parts[3] in IGNORED_DOCS_FOLDERS:
                continue
            for i in range(1, len(parts)):
                dir_path = '/' + '/'.join(parts[:i])
                prefixes.add(dir_path)

    directories = sorted(prefixes)

    s3.put_object(
        Bucket=bucket_name, Key=MANIFEST_KEY,
        Body=json.dumps(directories, indent=2),
        ContentType='application/json',
    )

    print(f"Directory list saved to s3://{bucket_name}/{MANIFEST_KEY}")
```
</details>


## Sphinx Preparation

1. Make sure to use the latest version of `nbsite` and that the `nbsite.validate_versioned` extension is part of the `extensions` list (which should be the case if `extensions` is not overridden in `conf.py` as it is added already included `shared_conf.py`).
1. Make changes similar to https://github.com/holoviz/hvplot/pull/1533/files. Notably, make sure `html_baseurl` is set in `conf.py` (e.g., `html_baseurl = 'https://hvplot.holoviz.org/en/docs/latest/'`)
1. Build the site locally and check the warnings, if any.

## Release Preparation

1. Open a PR to the repo with the changes from the previous section. The content of `doc/_static/switcher.json` should look like this, with the version (0.9.0 in the example) being the first one you aim to release part of the versioned website.

```json
[
  {
    "name": "0.9.0 (latest)",
    "version": "0.9.0",
    "url": "https://nbsite.holoviz.org/en/docs/latest/",
    "preferred": true
  },
  {
    "version": "dev",
    "url": "https://nbsite.holoviz.org/en/docs/dev/"
  }
]
```
   These URLs, together with the URL in `conf.py` for `html_theme_options['switcher']['json_url']`, don't exist yet so the switcher won't work on the site served on CloudFront until the DNS switch. If you want to try the switcher and get a closer experience to the final site after the DNS switch: (1) in this PR, you could temporarily replace `nbsite.holoviz.org` by the CloudFront domain name (`<some_hash>.cloudfront.net`) in these URLs, and deploy *dev* and *main* manually (as described later), and (2) update the `redirect-docs` code to map the CloudFront URL with the final domain by extending the if/elif block below (then deploy the lambda, create a new version, update the version number in the CloudFront distribution default behavior). Make sure to undo the changes in the PR before merging it (or before the final release).

```js
    if (domain == "d143q6f9lgtjhm.cloudfront.net") {
        domain = "hvplot.holoviz.org";
    }
```

1. Make sure the Github repository has access to the secrets `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` (check in the repo settings). If not, these secrets are available on 1Password.
1. On GitHub in the *Actions* tab, select the `docs` workflow and trigger a *dryrun* build from this working branch.
1. If successful, trigger a *dev* build from this working branch.

   <img width="340" height="337" alt="image" src="https://github.com/user-attachments/assets/524089ba-3fd7-4e92-b7cb-e0abd63b147f" />
1. Trigger now a *main* build with your targeted version from this working branch. This allows building the site as if the targeted version were already released. Later, when you make the actual release (of 0.9.0 in this example), the folders (`/en/docs/0.9.0` and `/en/docs/latest`) will be overridden by the files corresponding to the final release.

   <img width="335" height="330" alt="image" src="https://github.com/user-attachments/assets/1d75356a-f77b-4a1e-b8b7-c204a7c61864" />

1. Visit the site at its CloudFront address, which can be found on AWS under "Distribution domain name". Note that the switcher won't work (and probably some of the redirects logic of `redirect-docs`) on this site until the final domain name is set. This should anyway be enough to validate that the major parts of the site are served as expected.

   <img width="668" height="244" alt="image" src="https://github.com/user-attachments/assets/4c6b7e10-ceb5-4c38-a589-8f4d85084119" />

1. If OK, merge the PR.
1. When making the next dev release, check the docs workflow runs as expected and that the dev site served at the CloudFront URL is correctly updated.

## Release

1. Make a normal final release (usually pushing a tag to the repo).

## DNS Switch from Github Pages to CloudFront

1. Open the distribution and set the Alternative Domain Name (e.g. `hvplot.holoviz.org`)
1. Open Route 53 in AWS
1. Remove the CNAME pointing to github (e.g. hvplot.holoviz.org pointing to holoviz.github.io)
1. Add A and AAAA *alias* records pointing to the CloudFront distribution

   <img width="985" height="273" alt="image" src="https://github.com/user-attachments/assets/b0444119-4b78-4c03-8e4a-1acb8a1943a4" />

1. Wait for a few minutes and check if the new site is served

## Clean up after release

- Disable GitHub Pages on the repo
- Handle the dev site: set up a redirect from the old dev site to the new one (https://holoviz-dev.github.io/hvplot/ -> https://hvplot.holoviz.org/en/docs/dev), or simply remove it (remove the repo hosting the dev site in the https://github.com/holoviz-dev/ organisation)
- It's probably a good idea to update some links in the docs to point to the latest version, even if redirects are in place (e.g. https://hvplot.holoviz.org/tutorials/index.html to https://hvplot.holoviz.org/en/docs/latest/tutorials/index.html)

## Next release

1. Update `switcher.json` right before making a non-dev (e.g. 0.9.1) release.

(We might automate this part.)