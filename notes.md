# Hyperqueue Test 

### Current Git Commit 

as of 21/09/2025 Alessio Test
file:///Users/jennysmith/Library/Containers/com.microsoft.Outlook/Data/tmp/Outlook%20Temp/execution_report_2025-09-20_15-08-59.html

84fb1f0194e4cda6e0dbec86e9587c03fc4da5b1

```
nextflow -c /home/alessiogalimi/hyperqueue.nextflow.config \
    run Meshinchi-Lab/rnafusion_nf \
    -r dev -profile hyperqueue \
    --tools all --input /home/alessiogalimi/Documents/input_rnafusion.csv \
    --genomes_base /bioinformatics_resources/genome_references/human/GRCh38/rnafusion_third_build/ \
    --outdir /bioinformatics_resources/genome_references/human/GRCh38/results_third_build/results_hqtest/ \
    --no_cosmic \
    -work-dir /home/alessiogalimi/nf_work
```

### Dev Branch Sync

59c7751f891596c715ece0b69c456a9958b16b1f

```
python3 -m venv venv
python3 -m pip install -r requirements.txt 
wget  https://raw.githubusercontent.com/Meshinchi-Lab/rnafusion_nf/refs/heads/hq_demo/hyperqueue.nextflow.config .

nextflow -c ./hyperqueue.nextflow.config \
    run Meshinchi-Lab/rnafusion_nf \
    -r dev \
    -profile hyperqueue \
    --tools arriba,ctatsplicing,starfusion,stringtie,fastp,salmon \
    --input ./sample_sheet.csv \
    --genomes_base /bioinformatics_resources/genome_references/human/GRCh38/rnafusion_third_build \
    --outdir /mnt/bioinformatics/nextflow_out/2025-09-22_rnafusion_demo \
    --no_cosmic
```


Summary:

    * added docker run options for uid and guid
    
    * defined workDir outside home directory