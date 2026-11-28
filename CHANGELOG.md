# Changelog

## [1.7.1]
- Add the export (PNG, SVG, R code) of the tables in the Monolix Tests tab
- Remove 'Rename' option with multiple selection

## [1.7.0]
- Add the `mlx-explorer.excludeArchive` setting to ignore the projects stored in an `archive` folder
- Update the RSE and shrinkage color code: yellow, then orange above 60 %, red above 80 % (RSE yellow now starts at 40 %)
- Replace the Settings tab with a warning icon on the runs whose files sit outside the run, in the sidebar and beside "Open in": clicking it on the run page offers to include them
- Allow to group several runs together.
- Add a "Rename run" action on the sidebar: it renames the project file, its run folder, the MonolixSuite sidecar files and the `.Internals` copy, then updates the paths they declare and the run's entry in `mlx-runs.json`

## [1.6.4]
- Add the possibility to display Fixed effect values with covariates
- Add the possibility to copy an image in cilpboard directly

## [1.6.3]
- Fix the Settings fix: also update the project copy in .Internals so estimations no longer need to be rerun

## [1.6.2]
- Fix shrinkage always display during the export even if it was disable

## [1.6.1]
- Add Shrinkage values in the parameter table
- Add a new section with Statistical tests values

## [1.5.4]
- Fix table header during horizontal scrolling
- Add a filter to display only simulated treatments and outputs for Simulx

## [1.5.3]
- Fix horizontal scrolling for truncated tables

## [1.5.2]
- Fix sync mlx-runs.json with new runs
- Fix the title alignment in model panel 

## [1.5.1]
- Fix several Keywords and Macros in syntax highlighting

## [1.5.0]
- Adds an Edit button on the Model tab
- Adds syntax highlighting in the Model tab and in the text editor
- Adds a Run descriptions page, fed by a hand-written `mlx-runs.json`
- Fix a bug where a dataset change wasn't detect by 'Include external files' fix

## [1.4.0]
- Adds the ability to export results as SVG or PNG images
- Adds a 'Copy R code' action: the table as a self-contained R data.frame

## [1.3.5]
- Avoid to aroudn non-zero value to 0
- Allow to open a 2nd run view

## [1.3.0]
- Optimize the run view
- Add two right click commands: OpenInApp and RevealInFolder
- Code cleanup

## [1.2.7]
- Rename the project
- Fix OpenVSX categories

## [1.2.5]
- Fix keyboard navigation in the project sidebar

## [1.2.0]
- Implement Simulx view
- Add setting fix for breaking paths

## [1.0.0]
- Initial public release
