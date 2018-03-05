![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/main-view-complete.png)

Once data has been analyzed either via [Statistical Filter](Statistical-and-Fold-Change-Filtering), [Benchmark Dose Analysis](Benchmark-Dose-Analysis), or [Functional Classification](Functional-Classifications), the layout of the main viewing window will change when an analysis is selected from one of the sections in the *Data Selection Area*.

Main Toolbar
------------

### File

![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/select-file-menu.png)

-   **Open Project:** Opens a dialog for selecting an existing `.bm2` file.
    -   The project file format for BMDExpress 2.2 is `.bm2` which is different than the original version of BMDExpress which used `.bmd` files. `.bmd` files can be loaded into BMDExpress 2.2 by using the “*Import BMD file function*” described below.
-   **Import Expression Data:** [Opens a dialog for choosing data to be imported into the current project.](How-to-Use-the-Application#import-dose-response-data)
-   **Import BMD File:** Imports a `.bmd` file (project file format from the previous version of BMDExpress).
-   **Save Project:** Saves the current project in `.bm2` format. If you wish to export data to be viewed in other software, [please see the section on exporting data.](Overview-of-the-Main-View/_edit#exporting-analyses)
-   **Save Project As:** Saves the current project under a different name.
-   **Close Project:** Closes the current project without exiting the program.
-   **Update Annotations:** Opens a dialog for [updating the annotation files](How-to-Use-the-Application#update-annotations) used to parse imported data into Entrez Gene IDs.

### Tools

![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/select-tool-menu.png)

-   **Prefilter:** [Reduce the number of data items for BMD computation, based on statistical significance of a response to increasing dose.](Statistical-Prefiltering)
-   **Benchmark Dose Analysis:** [Configure and execute benchmark dose computation.](Benchmark-Dose-Analysis)
-   **Gene Ontology Analysis:** [Configure and execute functional classification based on GO terms.](Functional-Classifications)
-   **Signaling Pathway Analysis:** [Configure and execute functional classification based on Reactome categories.](Functional-Classifications)
-   **Defined Category Analysis:** [Configure and execute functional classification based on user-defined gene categories.](Functional-Classifications#defined-category-analysis)

### Help

![](https://github.com/auerbachs/BMDExpress-2.0/blob/master/media/select-help-menu.png)

-   **Tutorial:** [A link to this documentation.](Home)
-   **Credits:** [A popup containing all contributors to the software.](https://github.com/auerbachs/BMDExpress-2.0)
-   **About:** [A popup containing general information about the software.](https://github.com/auerbachs/BMDExpress-2.0)
-   **License:** [A popup containing all license information regarding this software.](https://github.com/auerbachs/BMDExpress-2.0)

Data Selection Area
---------

The *Data Selection Area* is used to navigate among the various analyses that have been performed in the current project. The dropdown is for choosing a data view; imported data, filtered data, benchmark analyses, and categorical analyses. Within a data view, ticking boxes next to the experiment name causes the charts and results table to update, displaying the selected data set(s). Metadata for the highlighted row in the experiment list is displayed in the metadata panel at the bottom left.

### Data Selection Area Additional Functions

![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/select-export.png)

By right-clicking on an individual analysis, you can choose to `Rename`, `Remove`, or `export` the analysis.

### Exporting Analyses

Right-click on an individual data set, then click `Export` to export the analysis to a tab-separated text file.

You may also batch-export multiple analyses by multi-selecting analyses, then `Right-click` and choose `Export`.

### Spreadsheet View

Right-click on an individual data set in either [One-way ANOVA](One-way-ANOVA), [Williams Trend](Williams-Trend), [Oriogen](Oriogen), [Benchmark Dose Analysis](Benchmark-Dose-Analysis), or [Functional Classification](Functional-Classifications) sections, and select `Spreadsheet View`.

A new window will appear with the selected data and the Toggle, Visualization, Filter, Chart and Table panels displayed for that data. From this view you can click the `+ <-- Add/Remove dataset in visualizations` button and select additional data sets to view in that same popup. This is useful when you want to dig down into a subset of data from your analysis and/or compare different datasets. Any filters, selected rows, and charts viewed should not be affected by any other actions in the main window.

![](https://github.com/daniel-sciome/BMDExpress-2.0/blob/master/media/popup-spreadsheet-view.png)

Metadata Panel
--------------

This panel contains information about the currently selected analysis.

Toggles Panel
-------------

-   **Total Items:** The total number of rows in the currently selected analysis. When filters are applied, this will update to show *visible rows*/*total rows*.
-   **Apply Filter:** Turns filters on or off that are controlled with the [filter panel to the right](#filters-panel). If the panel is not visible, then click the `Show Filter` button.
-   **Mark Data:** When clicked, a search window appears, enabling text searching of GO terms, or Reactome categories. Data visible in the charts and table views is filtered according the search results.
-   **Hide/Show Filter:** Hides and shows the [filter panel](#filters-panel) on the right side of the window.
-   **Hide/Show Table:** Hides and shows the [results table](#results-table) at the bottom of the window.
-   **Hide/Show Charts:** Hides and shows the [charts](#charts) in the center of the window.

Visualizations Panel
--------------------

-   **Create Your Own Chart:** Brings up a workflow that enables creation of a user-defined chart. 5 chart types are available, with the user choosing axes from available columns in the table view, as appropriate. After completion of the workflow, the user-defined chart appears in the [charts panel](#charts).

-   **Select Chart View:** Shows [additional visualizations](#charts) based on analysis type.

Filters Panel
-------------

Allows the user to select and apply specific data filters. The options available in the filters panel differ based on the selected analysis type/result (i.e. [One-way ANOVA](One-way-ANOVA), [Benchmark Dose Analysis](Benchmark-Dose-Analysis), and [Functional Classification](Functional-Classifications)).

Filters update the data viewed in the charts and results table section as soon as they are entered. There is no need to click an *apply* button to render any changes to the filters. You do need to make sure that the `Apply Filter` button is checked in the [toggles](#toggles-panel) section though.

Results Table
-------------

The columns of the results table differ based on the current analysis.

-   [One-way ANOVA Results](One-way-ANOVA#one-way-anova-results)
-   [Benchmark Dose Results](Benchmark-Dose-Analysis#benchmark-dose-results)
-   [Functional Classification Results](Functional-Classifications#functional-classification-results)

You can sort columns by left-clicking on them, as well as resize and reorder the columns.

You can limit information shown in the [charts](#charts) by highlighting specific rows using `Shift + Left Click` and `Ctrl + Left Click`. The `Draw Selected Items` box must also be checked in the [toggles](#toggles-panel) panel.

It is not possible to export selected rows from the results table at this time, however it is possible to [export an entire analysis into a tab-delimited file](#exporting-analyses).

Charts
------

The central panel containing all visualizations for selected analyses.

The available visualizations differ for each analysis type.

-   [One-way ANOVA Visualizations](One-way-ANOVA#one-way-anova-visualizations)
-   [Benchmark Dose Visualizations](Benchmark-Dose-Analysis#benchmark-dose-visualizations)
-   [Functional Classification Visualizations](Functional-Classifications#functional-classification-visualizations)

Depending on your screen size, you may need to adjust some of the panels and/or use the vertical and horizontal scrollbars in the charts panel in order to see all of the available charts.

Charts may be enlarged by clicking on the arrow icon in the upper right of the chart.

Some charts have adjustable features that are found under the sprocket icon in the upper right of the chart.

**NOTE: In certain cases where there are a large number of data points not all of them are automatically rendered. In such cases the user has the option of selecting the checkbox "Show all graph nodes" to visualize all data points.**

![](https://github.com/auerbachs/BMDExpress-2.0/blob/master/media/popup-individual-chart.png)