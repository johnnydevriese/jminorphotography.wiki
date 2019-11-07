# Overview

Since S3 buckets do not allow underscores, and therefore `camel_case` naming of S3 buckets does not work. With that in mind, I think it seems reasonable to use use `kebab-case` throughout naming for S3 buckets, Glue Jobs, Glue Crawlers, Lambda functions and everything else to keep it consistent across the Data Lake infrastructure. I think using `camel_case` would be great in Pyspark 🐍code though. 

[Article on different case styles.](https://medium.com/better-programming/string-case-styles-camel-pascal-snake-and-kebab-case-981407998841) 

### Tags
Not sure what tags to use. Some things seem reasonable so we could filter down and reduce visual load (especially if not using multiple accounts for multiple environments. 

* env : [local/dev/stage/prod]
* app: [registration/exhibitor/event/abstract/floorplan]
* entity: [attendee/exhibitor/event]
* s3-origin: [raw/staging] (s3 bucket origin--for Glue Jobs) 
* s3-destination: [staging/processed] (s3 bucket destination--for Glue Jobs) 

# Kinesis Data Streams(KDS) & Kinesis Data Firehose(KDF) 🚒 

The Kinesis Firehose could be named `<service>-<environment>-<entity>`
However, if we end up having multiple accounts for each environment then we would not need to put the environment in the name. 

Note: we will be using singular and *not* plurals for entities-(Thx Austin)
For example, attendee **not** attendee**s**. Although this is a pretty contentious issue. I guess we just need to decide which we want to go with...

For example: `fuzion-registration-local-attendee`
This was chosen to aid in quicker navigation because each environments buckets would be grouped together. For instance the S3 bucket would look like:
* `fuzion-exhibitor-local-processed`
* `fuzion-exhibitor-local-raw`
* `fuzion-registration-local-processed`
* `fuzion-registration-local-raw`
* `fuzion-exhibitor-dev-processed`
* `fuzion-exhibitor-dev-raw`
* `fuzion-registration-dev-processed`
* `fuzion-registration-dev-raw`

Alternatively if raw/processed was put before the environment we would end up with:
* `fuzion-exhibitor-processed-dev`
* `fuzion-exbhibitor-processed-local`
* `fuzion-registration-processed-dev`
* `fuzion-registration-processed-local`
* `fuzion-exhibitor-raw-dev`
* `fuzion-exhibitor-raw-local`
* `fuzion-registration-raw-dev`
* `fuzion-registration-raw-local`

Would be open to any other ideas that would perhaps make this structure simpler or easier to navigate...

# S3 Buckets & Structure 

The S3 bucket structure would be an extension of the Kinesis Firehose naming convention.
One thing to consider is that I've read the recommendation to keep the product name out of naming convention. 
Obviously, we have gone against that 

As Austin has pointed out we want to avoid having needlessly complex buckets. So, we would want to ensure consistency with having a `raw`, `staging`, and `processed` bucket(s).

```
|fuzion-registration-local-raw
|
|---attendee
|    |
|    |---2019(year)
|        |
|        |---10(month)
|            |
|            |---26(day)
|                |
|                |---16(hour)
|                    |    foo.json
|                    |
|
|---option
|    |
|    |---2019
|        |
|        |---10
|            |
|            |---26
|                |
|                |---16
|                    |    bar.json
|                    |
```
It seems like a common pattern to keep the data lake zones separated. So I see the downstream processed bucket(s) structure as:
```
|fuzion-registration-local-processed
|
|---attendee
|    |
|    |---attendee-relationalized
|    |    |    output.snappy.parquet 
|    |    |
|    |
|    |---attendee-joined-with-something
|        |    output.snappy.parquet
|        |
|
|---option
|    |
|    |---option-parsed-or-something
|        |    output.snappy.parquet
|        |
```
This structure should allow us to create crawlers for each directory. That way each processed table would be able to be queried through Athena independently. 
Not sure what we would do if we joined a bunch of different tables together? I suppose whichever table would be considered the root. 🤔 

# Lambda Functions
// TODO: Would probably want to continue with the naming convention from KDS/KDF/S3, but this is really up to Ryan.

# Glue 

## Crawlers
Note: Crawler names must be unique. So, depending on if the we have different accounts for different environments then we would not have to put it in the name. For example, **local**-attendee-raw could just be attendee-raw.

## Jobs
We have a repo of scripts [fuzion-etl-scripts](http://github.com/klowd/fuzion-etl-scripts). Which has a Circle CI integration that pushes to an S3 bucket. We can then reference those scripts from the Glue Job. 

The folder structure of `fuzion-etl-scripts` should match our S3 folder structure. File naming will use `snake_case`.  
```
|src(root)
|
|---fuzion-registration-api(API/application)
|    |
|    |---attendee(entity)
|    |    |    relationalize_kinesis.py(pyspark script)
|    |    |    relationalize_cassandra.py
|    |
|    |---option
|        |    relationalize_kinesis.py
|        |    relationalize_cassandra.py
|
|---fuzion-exhibitor-api
|    |
|    |---exhibitor
|        |    relationlize_kinesis.py
|        |
```

### Pyspark (Glue Scripts)

[PEP 8 will be used](https://pep8.org/). 💣 

[Article on naming conventions](https://towardsdatascience.com/data-scientists-your-variable-names-are-awful-heres-how-to-fix-them-89053d2855be)
Key takeaways: 
* Variable/function names are `lower_case` and `separated_with_underscores`
* Named constants are in `ALL_CAPITAL_LETTERS`
* Classes are in `CamelCase`

Another thing to look into/standardize is single quote use vs double quotes. It seems most people use single quotes config type strings and double quotes for print statements. 
