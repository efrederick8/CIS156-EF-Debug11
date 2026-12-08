Hypothesis:
app.js doesn't have the right file extension to find storage.js so it needs js at the end.
Repair:
I added .js at the end of ./storage
Explanation:Because native browser modules require explicit file extensions in relative URL specifiers and do not infer .js, changing the import specifier in app.js from './storage' to './storage.js' will cause the browser to request /storage.js with a valid JavaScript MIME type and save the tasks