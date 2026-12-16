# DigDEGs

<!-- DIGDEGS_LATEST_RELEASE_START -->
**[Download the latest DigDEGs release](https://github.com/MJMJ666/DigDEGs/releases/latest)**

Current release: **v1.1.3**, with Practical User Manual **revision 2.0 (v2.0g)**. Optional cell sampling, comparison sets and descriptive expression-floor summaries complement the existing paired pseudobulk workflow.
<!-- DIGDEGS_LATEST_RELEASE_END -->


DigDEGs is a SeqGeq plug-in for **paired pseudobulk differential expression** between two cell populations. It aggregates RNA counts for each biological replicate and population, then compares the populations across matched replicates such as independent donors.

For data preparation, clustering, visualization, and gene-set scoring in SeqGeq, see the companion [SeuratEM repository](https://github.com/MJMJ666/SeuratEM).

## Install

1. Install SeqGeq and R. Set the plug-ins folder and R location in SeqGeq’s Diagnostics preferences, then install the R packages listed in `DigDEGs_Practical_User_Manual_v2.0g.docx`.
2. Place `DigDEGs_v1.1.3.jar` in your configured SeqGeq plug-ins folder. Keep one installed DigDEGs JAR at a time and store ZIP archives and development folders elsewhere.
3. Restart SeqGeq and open DigDEGs from the **Plugins** menu.

## Run a comparison

1. Select **Population A** and **Population B** from the same SeqGeq data object.
2. Choose the RNA features and a biological replicate parameter, such as donor ID. Review the pairing preflight and confirm which replicates are represented in both populations.
3. Enter descriptive labels for the MDS plot and heatmap. The replicate parameter defines the pairing.
4. Review the result tables, plots, and diagnostic report. Positive log2 fold changes and **Up** indicate higher expression in Population A.

## Documentation and support

- [DigDEGs Practical User Manual v2.0g (Word)](https://github.com/MJMJ666/DigDEGs/releases/download/v1.1.3/DigDEGs_Practical_User_Manual_v2.0g.docx) covers setup, pairing checks, automatic feature exclusions, results files, saved comparisons, the rationale for paired pseudobulk analysis and linked references.
- The **DigDEGs User Support Handoff** is the starting point for troubleshooting. Include the plug-in version, the comparison step, any exact error message, and the diagnostic report or relevant logs from the results folder.
- The **DigDEGs Source Handoff** contains implementation and build materials for developers.
- The **DigDEGs Development Audit** contains implementation and validation records.
- [Combined Analytical Methods Reference, revision 78 (Word)](https://github.com/MJMJ666/DigDEGs/releases/download/v1.1.3/SeuratEM_DigDEGs_Analytical_Methods_Reference_v1_2_11d.docx) and [technical Markdown companion](https://github.com/MJMJ666/DigDEGs/releases/download/v1.1.3/SeuratEM_Analytical_Methods_Technical_Reference_v1_2_11.md).

**Plugin source code:** The complete plugin implementation and build materials are provided in the [Source Handoff](https://github.com/MJMJ666/DigDEGs/releases/download/v1.1.3/DigDEGs_v1.1.3_SOURCE_HANDOFF.zip). GitHub's automatically generated **Source code (zip)** and **Source code (tar.gz)** archives contain only the tagged repository's README, not the plugin implementation.
