Vignette
* Make sure you show how to change the line colors for UCL, CL, LCL
* Handling of "New Data"
* note how important setting the right group is.

Things to do pre release
* np chart needs n in stat_qc description
* documentation for QC_lines() references require(rQC) may need to update this if the package name changes. 
* Make sure the c, u, np, p can handle missing data.
* warning or error if n = 1 for XbarR or XbarS chart style. 
* understand what is happening between factors and numeric for different chart types (make uniform)
  * Talk about ggplot( , aes(x,y, **group**)) 

Things to Do After the First Release
* setting LCL.lower_phyiscal_limit as number (start with this one)
* stat_QC options for 1 and 2 sigma display. 
* medianX mR (or something rational of the sort)
* violations
* labels for UCL, CL, LCL
* setting UCL.upper_phyiscal_limit as number

