![detectADAM pipeline](https://raw.githubusercontent.com/CelineBos/detectADAM/main/figures/detectADAM_logo.png)


# **Synopsis**

**detectADAM** (Accession Driven Analysis and Mining) is a Snakemake-based pipeline for the detection and analysis of viral sequences in publicly available sequencing datasets.

```bash
# Download workflow
git clone https://github.com/CelineBos/detectADAM
cd detectADAM

# Install dependencies via mamba or conda (https://github.com/conda-forge/miniforge)
mamba create -n detectADAM
mamba activate detectADAM
mamba env update --file envs/envs.yml

# Update config file (if required)
nano config.yaml
##config file is in the below format, please enter necessary paths
accession_file: /pathway/to/accession/txt/file ##REQUIRED
diamond_db: /pathway/to/diamond/database ##REQUIRED
eves: "/pathway/to/eve/file" # file of all EVEs that should be masked from references
reference: "pathway/to/reference/file(s)" # if you have multiple reference, concatenate them into one file

# Run Snakemake
snakemake -c <# of cores>  # e.g. 1 / 8 / all

```