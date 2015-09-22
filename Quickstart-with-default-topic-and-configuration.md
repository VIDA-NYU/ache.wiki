Run `ache` with Conda
---------------------------------------------

You can download `ache` from Binstar [2] with Conda [3] by running:

```bash
  conda install -c memex ache
```

Start `ache`:

     $./build/install/ache/bin/ache startCrawl -c config/sample_config -s config/sample.seeds -m config/sample_model -o output

Run `ache` without Conda
------------------------------------------------
Clone `ache`:

     $git clone git@github.com:ViDA-NYU/ache.git

Compile `ache`:

     $./script/compile_crawler.sh

Start `ache`:

     $./build/install/ache/bin/ache startCrawl -c config/sample_config -s config/sample.seeds -m config/sample_model -o output