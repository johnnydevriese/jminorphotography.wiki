The Kinesis Firehose could be named <service>-<environment>-<entity>
For exampe: fuzion-registration-local-attendees
This was chosen to aid in quicker navigation because each environements buckets would be grouped together. For instance the S3 bucket would look like:
* fuzion-exhibitor-local-processed
* fuzion-exhibitor-local-raw
* fuzion-registration-local-processed
* fuzion-registration-local-raw
* fuzion-exhibitor-dev-processed
* fuzion-exhibitor-dev-raw
* fuzion-registration-dev-processed
* fuzion-registration-dev-raw

Alternatively if raw/processed was put before the environment we would end up with:
* fuzion-exhibitor-processed-dev
* fuzion-exbhibitor-processed-local
* fuzion-registration-processed-dev
* fuzion-registration-processed-local
* fuzion-exhibitor-raw-dev
* fuzion-exhibitor-raw-local
* fuzion-registration-raw-dev
* fuzion-registration-raw-local
The S3 bucket structure would be an extension of the Kinesis Firehose naming convention.
```
|fuzion-registration-local-raw
|
|---attendees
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
|---options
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
|---attendees
|    |
|    |---attendees-relationalized
|    |    |    output.snappy.parquet 
|    |    |
|    |
|    |---attendees-joined-with-something
|        |    output.snappy.parquet
|        |
|
|---options
|    |
|    |---options-parsed-or-something
|        |    output.snappy.parquet
|        |
```