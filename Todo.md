Summary
![release plan 0.0.2](http://ggqc.r-bar.net/GIThub/release%200.0.2.PNG =200x)
Vignette
* Handling of "New Data"

**Post 0.0.1 Release**
* Fixed the bug with tukey distribution over 100 for median plots

**New Feature**
Pareto charts in ggplot - code for feature complete


***
**Errors to Resolve**
**Goals**
* simplify the use of stat_QC
  1. Use layering to make this happen in the
  2. Improve handling of dates. Right now a mR plot remove the first point in the list of dates rather than the first chronological date.  
   * the axis is rendered before processing so this will need to be done by the user at this time. Need to make notes in documentation. 
 

* Bells and Whistels for stat_QC function** 
  * setting LCL.lower_phyiscal_limit as number (start with this one)
  * setting UCL.upper_phyiscal_limit as number
  * stat_QC options for 1 and 2 sigma display. 
  * medianX mR (or something rational of the sort)
  * violations - points red when the fall outside the control limit. perhaps an optional color gradient when as points approach the three sigma limits. 
  * labels for UCL, CL, LCL

Documentation
* Add documentation about how to use the group="" to change the way XbarR functions are observed
* check for bug with stat_QC grouping and calculating statistics
* allow an XmR processing under special condition for QC_lines()


