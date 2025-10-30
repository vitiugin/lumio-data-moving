# LUMI-O Data Management Guide

This document provides a streamlined guide for accessing and managing data on LUMI-O, the object storage service at LUMI.

---

## Access Setup & Configuration

Follow the official documentation for the most detailed and up-to-date instructions: [LUMI-O Authentication Instructions](https://docs.lumi-supercomputer.eu/storage/lumio/auth-lumidata-eu/).

### Quick Setup Steps (TL;DR)

1.  **Login & Key Generation:** Access the authentication portal: [https://auth.lumidata.eu/](https://auth.lumidata.eu/).
2.  **Generate Keys:** Navigate to your corresponding project and generate a new **Access Key** and **Secret Key**.
    * *Note:* Use a descriptive custom description and set a duration (maximum 1 year).
3.  **LUMI Configuration:** Once connected to LUMI via the terminal:
    * Load the required module: `module load lumio`
    * Run the configuration utility: `lumio-conf`
    * You will be prompted to provide your **Project Number**, **Access Key**, and **Secret Key** generated in the previous step.

---

## Data Transfer and Verification with `rclone`

LUMI provides a list of useful commands for data management: [LUMI-O Clients General Guide](https://docs.lumi-supercomputer.eu/storage/lumio/clients-general/).

The following instructions use generic placeholder like `<PROJECT-ID>` for 462000XXX, but are tailored to the LUMI scratch space structure.

### Basic Commands

1.  **List Existing Buckets:**
    ```bash
    rclone lsd lumi-<PROJECT-ID>-private:
    ```
2.  **Create a New Bucket:**
    Create a bucket named `my-new-bucket` in your project:
    ```bash
    rclone mkdir lumi-<PROJECT-ID>-private:my-new-bucket
    ```

### Copying Data to LUMI-O

Use `rclone copy` to move files from your LUMI project scratch space to a bucket.

*Example (Copying the entire contents of a local directory to a bucket folder):*

```bash
rclone copy /scratch/project_<PROJECT-ID>/users/<USER>/checkpoints/local_data_dir lumi-<PROJECT-ID>-private:my-new-bucket/remote-data-folder
```

### Data Verification (Crucial Step)

`rclone check` is the most reliable method for verification of the data after a transfer. 

1. Recommended Verification: `rclone check` compares the files in the local source directory with the remote destination, ensuring they match based on size and checksum (if available).

```bash
rclone check /scratch/project_<PROJECT-ID>/users/<USER>/checkpoints/local_data_dir lumi-<PROJECT-ID>-private:test-bucket/remote_data_folder
```

2. Pre-check for Large Transfers: For large transfers, you can first use `rclone sync --dry-run` to quickly identify missing or extra files without transferring anything. If this reports no errors, proceed with the more thorough `rclone check`.

```bash
rclone sync --dry-run /scratch/project_<PROJECT-ID>/users/<USER>/checkpoints/local_data_dir lumi-<PROJECT-ID>-private:test-bucket/remote_data_folder
```

### Copying Data Back from LUMI-O

To retrieve data from LUMI-O back to your scratch space, simply reverse the source and destination in the `rclone copy` command:

```bash
rclone copy lumi-<PROJECT-ID>-private:test-bucket/remote_data_folder /scratch/project_<PROJECT-ID>/users/<USER>/checkpoints/local_data_dir
```

## Sbatch Script for Automated Transfer
You can wrap the copy and check operations into a Slurm batch script for reliable execution on the cluster.

Example Usage:

```bash
sbatch copy_and_check.slurm /scratch/project_<PROJECT-ID>/users/<USER>/checkpoints/local_data_dir lumi-<PROJECT-ID>-private:test-bucket/remote_data_folder
```

This script ([copy_and_check.slurm](copy_and_check.slurm)) is designed to copy all files from the local source directory to the remote bucket folder and then run a full rclone check to ensure correctness.

