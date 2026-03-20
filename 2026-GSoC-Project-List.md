## **Sub-Organization Name**

HoloViz

## Getting Started

New contributors must read the [contributing guide](https://holoviz.org/contribute.html), especially the AI README, and learn the basics of [HoloViz](https://holoviz.org/index.html). Also they should read through some of the [examples](https://examples.holoviz.org/).

To be considered as a GSoC student, reach out on [Discord](https://discord.com/invite/rb6gPXbdAr) on **#2026-gsoc** with a Google Docs link that answers the following questions:

1. What's your name?
2. Why are you interested in HoloViz?
3. Have you used HoloViz? Through academia, work, or just for fun?
4. If so, show us something you made with it, anything you're proud of!
5. Which project idea excites you most, and why?
6. Anything else worth knowing? Whatever feels relevant!

Please **ensure the Google Docs' View permissions is granted** to `a.holoviz.dev@gmail.com` (or make it public if you don't mind others reading it).

Having a PR merged is great; it shows that you are familiar with GitHub, but don't worry too much about number of PRs merged, etc. We personally care more about **cool things built and problems** you solved using HoloViz packages! However, please do not tag us unless it's been days and you haven't been replied to.

Note, if you're going to use AI, be sure you're willing to read through it yourself too, because we might have to sift through hundreds of applications! Few tips: it's not fun to read through pages of AI generated text, less is more, and imagine yourself as the reviewer. Lastly, be sure to actually register on the official [GSoC](https://summerofcode.withgoogle.com/register/contributor) page.
## **Mentors**

* @ahuang11 (Andrew Huang)  
* @amaloney (Andy Maloney)

---

## **Project Ideas**

---

### **Idea Title**

Lumen \+ Xarray Integration

### **Abstract**

Extend Lumen’s data and AI pipelines to work natively with xarray datasets, enabling declarative analytics and visualization workflows across labeled, multidimensional, and geospatial data.

### **One line project**

Bring first-class xarray support to Lumen for scalable, labeled, and scientific data analysis.

### **Intensity**

Hard (350 hours)

### **Priority**

High

### **Involves**

Lumen, xarray, DuckDB, xarray-sql, geospatial analytics, probabilistic modeling, scientific data workflows

### **Mentors**

@ahuang11, @amaloney

### **Technical Details**

Lumen is an open-source Python framework for building extensible, domain-aware AI data applications. Lumen allows users to ask questions about datasets in natural language, while keeping the entire analysis explicit, reproducible, and grounded in Python. Lumen currently operates primarily on tabular data through DuckDB-backed DataFrames, which works well for many fields, but scientific users often need to work with multidimensional, labeled datasets like those from xarray (e.g. stacks of microscope or satellite images). This project introduces native xarray support for Lumen by designing an `XarraySource` that responds to queries on labeled N-dimensional data. Integration with `xarray-sql` or similar mechanisms will allow SQL-like filtering and aggregation while preserving xarray semantics. This will make it easy to dig through xarray data to perform spatial, temporal, or domain-specific queries, and interactively analyze gridded and N-dimensional datasets while preserving metadata, coordinates, and compatibility with tools like Dask, PyMC, and anndata.

### **Helpful Experience**

Python scientific stack (xarray, numpy, pandas), SQL or query planners, distributed or lazy computation, geospatial or scientific data analysis

[https://github.com/alxmrs/xarray-sql](https://github.com/alxmrs/xarray-sql) 

### **First steps**

Explore Lumen Source abstractions, prototype a minimal XarraySource, evaluate xarray-sql query translation approaches

---

### **Idea Title**

**Panel / HoloViews MCP Integration**

### **Abstract**

Implement a Model Context Protocol (MCP) integration for Panel and HoloViews, enabling AI agents to generate, modify, and render visualizations directly in LLM chat services, like ChatGPT or Claude UI.

### **One line project**

Enable AI agents to create and manipulate HoloViz dashboards via MCP.

### **Intensity**

Moderate (350 hours)

### **Priority**

Medium

### **Involves**

Panel, HoloViews, MCP, LLM tooling, cloud and remote data access

### **Mentors**

@ahuang11, @amaloney

### **Technical Details**

This project builds an MCP Apps–compatible server for Panel and HoloViews that exposes rich, interactive capabilities such as creating and updating plots, streaming data, and exporting outputs, delivered as interactive UI resources rather than plain text. MCP Apps extend the Model Context Protocol by letting tools return sandboxed, embedded interfaces (dashboards, forms, visualizations) that render directly inside MCP clients and support bidirectional communication with the host. Focusing on safe, sandboxed execution and compatibility with cloud-hosted datasets and services, this work enables AI-driven workflows where LLM agents can automatically compose, update, and interact with visualizations inline, turning HoloViews and Panel into first‑class interactive UIs within agent conversations and broader application contexts.

### **Helpful Experience**

FastMCP knowledge, Zarr, Parquet, interest in AI-driven tooling

[https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)

[https://earthmover.io/blog/announcing-data-marketplace](https://earthmover.io/blog/announcing-data-marketplace)

### **First steps**

Study the MCP specification, prototype a minimal MCP endpoint for Panel, define supported visualization operations

---

## AI Tooling

We appreciate the utility of artificial intelligence (AI) tools in modern software development. However, we expect full disclosure of any AI tools used to assist the development of HoloViz projects during Google Summer of Code.
