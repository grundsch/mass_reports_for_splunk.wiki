Various hacks to the PDF generating scripts are needed to get a proper formating. These are overwritten by any Splunk upgrade. 

!! I had to set the default PDF report layout to A3 and Landscape. Individual settings in the scheduled view does not work (i.e. is not used). !!
 
### Larger charts
Charts have a hardcoded size, and are made for A4 or Letter (I think). For the A3 Layout we choosed, they are too small and truncates labels heavily.

The following changes hardcode a bigger value:
```
# [~/lib/python2.7/site-packages/splunk/pdf]> diff -u pdfgen_chart.py.old pdfgen_chart.py
--- pdfgen_chart.py.old 2015-01-21 15:20:03.161939270 +0100
+++ pdfgen_chart.py   2015-01-21 15:23:39.701480429 +0100
@@ -108,7 +108,7 @@
 class Chart(SvgBasedViz):
     def __init__(self, data, fields, props, runningAsScript=False):
-        SvgBasedViz.__init__(self, data, fields, props, width=600, height=350, genSvgScriptName="gensvg.js", runningAsScript=runningAsScript)
+        SvgBasedViz.__init__(self, data, fields, props, width=1200, height=350, genSvgScriptName="gensvg.js", runningAsScript=runningAsScript)
 class Map(SvgBasedViz):
     def __init__(self, data, fields, props, runningAsScript=False):
```

### Top alignment in table cells
Tables have a default bottom cell aligment. The following hack makes it top aligned, as on the web gui.
```
# [~/lib/python2.7/site-packages/reportlab/platypus]> diff -u tables.py.old tables.py
--- tables.py.old 2014-07-30 01:26:20.000000000 +0200
+++ tables.py  2014-11-14 11:23:12.000000000 +0100
@@ -42,7 +42,7 @@
     color = 'black'
     alignment = 'LEFT'
     background = 'white'
-    valign = "BOTTOM"
+    valign = "TOP"
     href = None
     destination = None
     def __init__(self, name, parent=None):
```
