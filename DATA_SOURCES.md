# Data sources and licenses

The licenses below apply to the individual datasets. The project code and the credits for the original team are described in the [README](README.md).

## Bitext customer support queries

[`data/bitext_1000_customer_queries.json`](data/bitext_1000_customer_queries.json) contains a 1,000-row subset of the [Bitext customer support dataset](https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset) by Bitext, published under [CDLA-Sharing-1.0](https://cdla.dev/sharing-1-0/). ClaimGuard selected records, renamed columns, and added query identifiers. The JSON carries this notice in its first record.

## Online Terms of Service clauses

[`data/1000_real_company_policies.json`](data/1000_real_company_policies.json) contains a 1,000-clause subset of [Online Terms of Service](https://huggingface.co/datasets/joelniklaus/online_terms_of_service) by Kasper Drazewski and co-authors, prepared for Hugging Face by Joel Niklaus and Veton Matoshi. ClaimGuard selected clauses and added document, company, and topic metadata. The data card specifies [CC BY-NC 2.5](https://creativecommons.org/licenses/by-nc/2.5/) for the underlying dataset. [Original paper and citation](https://aclanthology.org/2021.nllp-1.1/).

## Files sourced separately

The LegalBench export, vendor document copies, and detailed benchmark outputs that include vendor passages are outside this public copy. The evaluation scripts and aggregate metrics remain available.
