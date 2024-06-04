# Data Creation

This document provides an overview of the `main_create_data.py` script, which is responsible for creating and tokenizing patient sequences for pretraining and fine-tuning.

## Overview

The script follows these steps:

### 1. Load Configuration
- **Description**: Loading the configuration from a specified path.
- **Function**: `load_config`
- **Module**: `ehr2vec.common.config`

### 2. Azure Data Pretrain Setup
- **Description**: Sets up the Azure path context if the environment is set to 'azure'.
- **Class**: `AzurePathContext`
- **Module**: `ehr2vec.common.azure`

### 3. Prepare Directory
- **Description**: Prepares the directory for data processing.
- **Class**: `DirectoryPreparer`
- **Module**: `ehr2vec.common.setup`

### 4. Feature Creation and Processing
- **Description**: Checks if the features are already created and, if not, creates and saves them.
- **Functions**: 
  - `check_directory_for_features`
  - `create_and_save_features`
- **Modules and Classes**:
  - `ehr2vec.common.utils`
  - `ehr2vec.data.concept_loader.ConceptLoaderLarge`
  - `ehr2vec.data_fixes.handle.Handler`
  - `ehr2vec.data_fixes.exclude.Excluder`

### 5. Splitting Batches
- **Description**: Splits the data into batches.
- **Class**: `Batches`
- **Module**: `ehr2vec.data.batch`

### 6. Tokenization
- **Description**: Tokenizes the data.
- **Classes**:
  - `EHRTokenizer`
  - `BatchTokenize`
- **Module**: `ehr2vec.data.tokenizer`, `ehr2vec.data.batch`

### 7. Save Data
- **Description**: Saves the tokenized data to the blobstore if the environment is set to 'azure'.
- **Function**: `save_to_blobstore`
- **Module**: `ehr2vec.common.azure`

## Relevant Files and Symbols

- **Functions**:
  - `load_config`
  - `check_directory_for_features`
  - `create_and_save_features`
  - `save_to_blobstore`
- **Classes**:
  - `AzurePathContext`
  - `DirectoryPreparer`
  - `ConceptLoaderLarge`
  - `Handler`
  - `Excluder`
  - `Batches`
  - `EHRTokenizer`
  - `BatchTokenize`
