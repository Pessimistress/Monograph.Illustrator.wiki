The debug mode is for developers who work with Monograph's source code.

To turn on debug mode, check *Debug mode* in the fly out menu of the Monograph panel.  
When debug mode is on, the exported prototype: 
- use readable paths as object names instead of minifying them
- output formatted data.js
- link to Monograph runtime source instead of the minified version. The location of the source is set by the variable **devServer** in **export.jsx**.
- link to extension files instead of copying them locally. 