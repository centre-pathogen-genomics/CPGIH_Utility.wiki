Another one specific to the CPG-IH data storage and sharing system, this time to tidy up the duplicated data that we use to generate the sharing links - deleting data that was shared more than 30 days ago.  
It takes one positional argument, the path to your `public_html/tmp` directory.  

Example:
```bash
bash ~/Tools/CPGIH_Utility/Scripts/tidy_public_html.sh ~/public_html/tmp/
```