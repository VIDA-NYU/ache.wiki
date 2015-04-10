Install `ache` with Conda
---------------------------------------------

You can download `ache` from Binstar [2] with Conda [3] by running:

```bash
  conda install -c memex ache
```

Start `ache`:

     $ache startCrawl output config/sample_config config/sample.seeds config/sample_model libs/langdetect-03-03-2014.jar

Run `ache` without Conda
------------------------------------------------
Clone `ache`:

     $git clone git@github.com:ViDA-NYU/ache.git

Compile `ache`:

     $./script/compile_crawler.sh

Start `ache`:

     $./build/install/ache/bin/ache startCrawl output config/sample_config config/sample.seeds config/sample_model libs/langdetect-03-03-2014.jar