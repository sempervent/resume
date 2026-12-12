# Achievement verification

These are the questions worth answering before the next résumé edit. Do not put a guessed number into `metrics`. Add a metric only after the source is identified, with `verification.sources` set and `review_required` cleared when the owner is satisfied.

Owner answers below were applied on 2026-12-03. Each applied number is copied into `data/achievements.yaml` with this file as its source. Approximate figures stay approximate. Raster volumes, the recognition name, and open-source adoption stay unquantified.

## Priority questions

1. `bold-penguin-prefect-migration` and `bold-penguin-delivery-standardization`.
   How many engineering teams or services used the shared Prefect and CI/CD path? The résumés say "across engineering teams" and do not give a count. A count would show scope of technical leadership without changing the title. Source: internal Bold Penguin design notes or the owner's recollection. Likely not public in detail. Question: How many teams or production services adopted the Prefect 2 workflows or the shared GitHub Actions path, and can that number be stated publicly?

   Three engineering teams used the shared Prefect and CI/CD path.

   Applied. Both statements now say three engineering teams. Metric value `3` on each. No further public detail. 

2. `bold-penguin-api-message-queue` and `bold-penguin-document-microservices`.
   The résumé says "high-load" and, in the CV, improved performance, with no throughput or latency figure. Source: service dashboards or load-test notes. Treat production volumes as non-public unless Bold Penguin agrees. Question: What document volume, queue depth, or latency change can be described publicly, if any?

We averaged about 1700 documents a day.

Applied. Both statements say about 1,700 documents a day. The metric value stays `about 1700`, not an exact count. This is owner recollection recorded in this file, not a Bold Penguin dashboard export.

3. `bold-penguin-runtime-routing`.
   Question: Roughly how many workflow types, or what range of input sizes, drove the EC2 versus Fargate choice? Is a range public?

there were 5 workflow types, a range of input sizes from 1 attachment to 50, and the price drove EC2 vs Fargate

Applied. The statement says five workflow types, price, and 1 to 50 attachments. No cost-savings figure was stated, so none was added.

4. `ornl-geoparquet-platform` and `ornl-spatial-database-analytics`.
   Question: What raster collection size, dataset count, or geometry count can be stated in a public résumé? Possible sources are project design docs or published technical reports such as the geospatial workflow report in `data/publications.bib`. Confirm public releasability before adding a figure. Do not use an internal-only volume.

   None can be explained publicly.

   Applied by leaving both statements unchanged and adding no metric.

5. `ornl-raster-vector-pipelines` and `ornl-airflow-k8s-migration`.
   Question: How many production workflows or scheduled pipelines were in the Airflow or Prefect estates you operated, and how often did they deploy? Deployment frequency and pipeline count are the useful pair. Mark anything internal as not for the public PDF.

The airflow pipeline worked for about 95% of utilities and the prefect deployment was setup to operate ad-hoc for 20+ and growing flows and 3 scheduled flows.

Applied. Utility coverage is on `ornl-airflow-k8s-migration` as about 95%. Prefect counts are on `ornl-raster-vector-pipelines` as more than 20 ad-hoc flows, still growing, and 3 scheduled flows. The answer did not name a second system, so the figures stay on the two achievements in the question.

6. `ornl-naerm-services`.
   Question: How many data products or partner exchanges did the OpenAPI services support? Confirm the NAERM-RTSA name is still appropriate on a commercial résumé.

   Just use NAERM for the name. It served multiple data products but below 100.

   Applied. Generated text says NAERM and fewer than 100 data products. The 2026 TeX still says NAERM-RTSA. The bound is not stored as 100.

7. `ornl-sqa-and-data-council`.
   Question: Was the SQA role a chair of a standing board with a defined membership, and for which dates? A membership count is optional. Do not describe this as laboratory-wide authority; the source limits it to the division board and Data Council participation.

   The SQA role was a standing board with a defined membership for the last year of the first employment at ORNL that was not a contract position.

   Applied as the last year of the Data Engineer appointment, which is that non-contract role. No membership count and no month range. The Data Engineer end date is still year precision, 2022. 

8. `ornl-covid-tracking`.
   Question: What was the name of the recognition, and should it appear? The sources say "distinguished recognition" and do not name it.

   I do not recall the name.

   Applied by leaving the recognition unnamed.

9. `ornl-parcel-monitoring`.
   Question: Is the public wording, without the sensitivity adjective used in the 2026 TeX, acceptable? Are Kafka, TimescaleDB, and AWS accurate and releasable together?

    Yes.

    Applied. `review_required` is cleared. Kafka, TimescaleDB, and AWS stay in the public statement. The sensitivity adjective stays out.

10. `ornl-llm-data-discovery`.
    Question: Is the retrieval-augmented workflow public, and was it a prototype or an operational tool? Do not add a user count unless you have one you can publish.

    It is not a public workflow.

    Applied as a disclosure note. The one-sentence wording already in the 2026 résumé still renders. It is not described as a released tool, and no user count was added.

11. `resurety-energy-application` and the Specrabella records.
    Question: Which employer should carry the map-based energy application: REsurety, Specrabella, or both for different deliverables? This is the main factual conflict in the inventory.

    Spectrabella, it was for contract with REsurety.

    Applied. The achievement renders under Specrabella and says the work was a REsurety contract. The résumé spelling Specrabella is unchanged. The REsurety employment record remains in `data/experience.yaml` with `featured: false` and is not on a profile.

12. `parqonaut`.
    Question: Should résumés move from "releases through v0.9.2" to a newer tag once that tag exists? Do not cite v0.12.0 until it is a GitHub release. Are there external users or downstream dependents you can name?

    no downstream users yet

    Applied in the PARQONAUT maturity note. No user count was added. The release line stays at tag v0.9.2.

13. Open-source maintenance.
    Question: For DOTS and NUMBRANE, is there a user or install count you actually know? Stars on 2026-11-24 were not evidence of adoption (DOTS had 1, the others 0). Leave adoption unstated if you do not have a source.

    I do not have a source of adoption for either.

    Applied in the DOTS and NUMBRANE maturity notes. No install count was added.

## Explicitly not requested

Team sizes, budgets, and clearance status are not in the sources. Do not add them to fill space. GCP and Azure are on the skill list because the 2026 résumé lists them; there is no achievement that shows a GCP or Azure system. Remove them from `data/skills.yaml` if that listing overstates hands-on use.
