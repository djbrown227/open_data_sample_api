````markdown
# NYC Open Data Sampler  

A lightweight tool for working with massive NYC Open Data datasets that often contain tens or even hundreds of millions of rows. Instead of trying to download and process everything at once, this tool lets you **randomly sample subsets of data** (in this case by full days, which makes sense for transit and other time-based datasets).  

The goal is to make these huge datasets accessible to people who typically use tools like **Excel, Tableau, or Google Sheets**—without needing heavy infrastructure.  

## Features
- Random sampling of large datasets (current implementation: by full days).  
- Designed for NYC Open Data API but can be extended to other APIs.  
- Keeps datasets manageable while preserving representativeness.  
- Useful for data exploration, prototyping, and building data stories.  

## Why This Matters
NYC Open Data is a goldmine of information, but many of its most valuable datasets are far too large for everyday tools. By sampling smartly, we make them approachable for **students, analysts, and data storytellers**.  

## Usage
1. Clone this repo.  
2. Run the script with your dataset endpoint and parameters.  
3. Get a manageable, randomly sampled dataset you can use in Excel, Tableau, etc.  

```bash
# Example
python sample_open_data.py --endpoint <API_ENDPOINT> --days 5
````

## For Datathon Students

This tool was created with events like the [MHC++ Datathon](https://mhcdata.org/) in mind, where the focus is **telling data stories**. If you’re participating:

* Think about the *story* your data tells, not just the numbers.
* Ask: What insight or change does this dataset point to?
* Don’t worry about using “big tools”—start small with the sample and build up.

## Want More?

If you’d like additional scripts that interact with the **NYC Open Data API** in interesting ways—or have ideas you’d like to explore—feel free to **reach out**.

---

**Author**: Daniel Brown
