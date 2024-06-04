# Data Creation
This document provides an overview of the `main_create_data.py` script, which is responsible for preparing and processing data for further use in the Azure environment.
## Overview

The script follows these steps:

1. **Load Configuration**: The script starts by loading the configuration from a specified path. This is done using the `load_config` function from the `ehr2vec.common.config` module.

2. **Azure Data Pretrain Setup**: If the environment is set to 'azure', the script sets up the Azure path context. This is done using the `AzurePathContext` class from the `ehr2vec.common.azure` module.

3. **Prepare Directory**: The script prepares the directory for data processing. This is done using the `DirectoryPreparer` class from the `ehr2vec.common.setup` module.

4. **Feature Creation and Processing**: The script checks if the features are already created using the `check_directory_for_features` function from the `ehr2vec.common.utils` module. If not, it creates and saves features using the `create_and_save_features` function. This function uses `ConceptLoaderLarge` from the `ehr2vec.data.concept_loader` module, `Handler` from the `ehr2vec.data_fixes.handle` module, and `Excluder` from the `ehr2vec.data_fixes.exclude` module.

5. **Splitting Batches**: The data is then split into batches using the `Batches` class from the `ehr2vec.data.batch` module.

6. **Tokenization**: The script tokenizes the data using the `EHRTokenizer` class from the `ehr2vec.data.tokenizer` module and `BatchTokenize` class from the `ehr2vec.data.batch` module.

7. **Save Data**: If the environment is set to 'azure', it saves the tokenized data to the blobstore. This is done using the `save_to_blobstore` function from the `ehr2vec.common.azure` module.

## Relevant Files and Symbols

- `load_config` function
- `AzurePathContext` class
- `DirectoryPreparer` class
- `check_directory_for_features` function
- `create_and_save_features` function
- `ConceptLoaderLarge` class
- `Handler` class
- `Excluder` class
- `Batches` class
- `EHRTokenizer` class
- `BatchTokenize` class
- `save_to_blobstore` function