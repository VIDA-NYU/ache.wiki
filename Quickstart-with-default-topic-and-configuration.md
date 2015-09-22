Clone `ache`:

     $git clone git@github.com:ViDA-NYU/ache.git

Compile `ache`:

     $./script/compile_crawler.sh

Start `ache`:

     $./build/install/ache/bin/ache startCrawl -c config/sample_config -s config/sample.seeds -m config/sample_model -o output

You can build the page classifier in sample_model by using the test data provided in the repository:
   
     $./build/install/ache/bin/ache  -c config/sample_config/stoplist.txt -o model_output -t config/sample_training_data