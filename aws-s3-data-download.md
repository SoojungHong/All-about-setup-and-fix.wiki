1. Downloading the multiple files from AWS s3 

===================================
  how to download files to local 
===================================
1. go to directory where you want to download files

2. do follwoing command aws s3 cp s3://bucket-name/<file_names> 
  
$ aws s3 cp s3://bucket/folder/file.txt .