# Vatsalya Baranwal

I work on data pipelines, reporting and software testing. These projects show how I check whether a dataset is complete, trace problems back to individual records and decide what a report can support.

## How much can one day of hiring data tell us?

[Hiring Observatory](https://github.com/VatsalyaB/hiring-observatory) collects job listings from different recruitment platforms. If an employer feed fails, an apparent fall in vacancies can be a collection problem. I check the coverage of each run before comparing results.

The published pilot captured **469 observable vacancies across three employers on one day**. All three sources reported that day. The snapshot describes those employers at that point in time. Establishing a trend would require comparable observations on multiple dates.

Explore the [pilot dashboard and methodology](https://github.com/VatsalyaB/hiring-observatory/tree/main/docs/evidence) or [review the verification steps](https://github.com/VatsalyaB/hiring-observatory#verify-locally). The public project includes synthetic test fixtures and aggregate results. Raw adverts stay private.

## Can an analyst trust the incoming records?

My [Python data quality example](https://github.com/VatsalyaB/poe-data-samples/blob/main/poe_data_quality.py) generates 25,000 synthetic items, checks the schema, missing values, ranges and uniqueness, then compares distributions with a baseline. A console summary makes individual failures easy to scan. A JSON report preserves the results for further analysis.

## What changed in the hourly figures?

The [SQLite analysis](https://github.com/VatsalyaB/poe-data-samples/blob/main/poe_currency_tracker.py) uses 10,000 simulated game trades over seven days. It rolls trades into hourly summaries, calculates moving averages with window functions and flags unusual exchange rates for investigation.

Both examples run on synthetic data. The [setup guide](https://github.com/VatsalyaB/poe-data-samples#setup) also covers a separate [streaming collector](https://github.com/VatsalyaB/poe-data-samples/blob/main/poe_stash_pipeline.py) that uses checkpoints to resume a live feed after interruption.
