[Video tutorial demonstrating how to setup statistical filtering](https://www.youtube.com/watch?v=YmzF4rXagzo&list=PLX2Rd5DjtiTeR84Z4wRSUmKYMoAbilZEc&index=6)

ANOVA, Williams trend, Oriogen, and fold change filters can be used to remove probes with small or statistically insignificant dose dependent expression changes. Note: The user can model all probes that are loaded withoutfiltering beforehand. We recommend filtering to reduce noise and modeling run time.

The number of probe sets contained within a given genomics platform is typically on the order of tens of thousands. By selecting only probe sets with a statistically significant dose response, the computation required to complete the subsequent analysis steps is minimized. One-way ANOVA, together with a false discovery rate correction[2] for multiple comparisons, Williams trend test, _**blah-blah**_, and Oriogen _**blah-blah**_ are provided.

After choosing a data set(s) from the Data Tree, select 'One-way ANOVA', 'Williams Trend', or 'Oriogen' from the 'Tools' menu.

![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/select-anova.png)

[Video tutorial describing data filtering setup in detail](https://www.youtube.com/watch?v=YmzF4rXagzo&index=6&list=PLX2Rd5DjtiTeR84Z4wRSUmKYMoAbilZEc)

### One-Way ANOVA / Williams Trend Test Options

-   **Adjusted P-value Cutoff:** A filter based on the adjusted *p*-value calculated using the multiple testing correction. Set to 0.05 by default; also includes 0.1 and 0.01 as default options, but you can enter any value.
-   **Multiple Testing Correction:** False discovery rate correction.[2]
-   **Filter Out Control Genes:** Remove platform specific internal control genes (e.g. AFFX\_xxxxx) from the analysis.

Configure ANOVA/Williams and Fold Change options. Click 'Start'.

![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/popup-anova-parameters.png)

### Oriogen Options

-   **P-Value Cutoff:** blah-blah
-   **Number of Initial Bootstrap Samples:** blah-blah
-   **Shrinkage Adjustment Percentile:** blah-blah
-   **Multiple Testing Correction:** False discovery rate correction.[2]
-   **Filter Out Control Genes:** Remove platform specific internal control genes (e.g. AFFX\_xxxxx) from the analysis.

Configure Oriogen and Fold Change options. Click 'Start'.

![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/popup-oriogen-parameters.png)
#### Fold Change Parameters

-   **Use Fold Change Filter:** If this option is unchecked, all other options in this section will be disabled.
-   **Log Transformation:** Log base 2 transformation is the default for computing fold change, but base 10, *e* or no transformation are also available as options should they be appropriate to your data set. If your data is log transformed when it is loaded into BMDExpress then the "Log Transformation" box should be checked with the appropriate base selected.
-   **Fold Change**: A minimum fold change for inclusion in the BMD computation may be selected.

### Data Filtering Results

[Video tutorial describing data filtering results in detail](https://www.youtube.com/watch?v=YDOwjQtfLLc&index=7&list=PLX2Rd5DjtiTeR84Z4wRSUmKYMoAbilZEc)

Results are tabulated in the results table. Output consists of:

-   **Probe ID:** Unique identifier for the probe/probe set in the row.
-   **Genes:** List of genes included in unique probe/probe set.
-   **Gene Symbols:** Gene symbols included in probe/probe set.
-   **Df1:** Between dose group degrees of freedom
-   **Df2:** Within dose group degrees of freedom
-   **F-Value:** F-value from the one-way ANOVA. An F-value is defined as the variation between sample means / variation within the samples.
-   **P-Value:** Nominal P-value from the ANOVA
-   **Adjusted P-Value:** P-value following Benjamini-Hochberg correction
-   **Max Fold Change Value:** Maximum value for all fold change dose levels.
-   **Fold Change Dose Level 1, 2, etc…:** Fold change for each dose level from control.

![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/main-anova-complete.png)

At the top of the main panel, there is a set of [toggles](Overview-of-the-Main-View#toggles-panel) that control various aspects of the ANOVA analysis results view.

### One-way ANOVA Visualizations

**NOTE: In certain cases where there are a large number of data points not all of them are automatically rendered. In such cases the user has the option of selecting the checkbox "Show all graph nodes" to visual all data points.**

The default visualizations are:

-   Max Fold Change Vs. *-log<sub>10</sub> Adjusted *P*-value*

    ![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/anova-charts/mfc--log10-adjusted-p-value.png)
-   Max Fold Change Vs. *-log<sub>10</sub> Unadjusted *P*-value*

    ![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/anova-charts/mfc--log10-unadjusted-p-value.png)

There are more visualizations available after clicking on `Select Graph View` dropdown list:

-   **Unadjusted P-Value Histogram**

    ![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/anova-charts/unadjusted-p-value-histogram.png)
-   **Adjusted P-Value Histogram**

    ![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/anova-charts/adjusted-p-value-histogram.png)
-   **Best Fold Change Histogram**

    ![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/anova-charts/max-fold-change-histogram.png)
-   **Best Fold Change (Unsigned) Histogram**

    ![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/anova-charts/max-fold-change-unsigned-histogram.png)

### One-way ANOVA Filters

These parameters are changed via the [filter panel](Overview-of-the-Main-View#filters-panel). You must also make sure that the `Apply Filter` box is checked in the [toggles panel](Overview-of-the-Main-View#toggles-panel) for these filters to be applied. The filters will be applied as soon as they are entered; there is no need to click any *apply* button other than the checkbox.

-   **Adjusted P-Value:** Filter by adjusted (Benjamini-Hochberg) P-value from the ANOVA
-   **F-Value:** Filter by F-value
-   **Gene ID:** Filter by gene ID.
-   **Gene Symbol:** Filter by gene symbol.
-   **Max Fold Change:** Filter by max fold change value.
-   **Max Fold Change Unsigned:** Filter by max fold change unsigned value
-   **Probe ID:** Filter by probe/probe set ID.
-   **Unadjusted P-Value:** Filter by unadjusted P-value from the ANOVA