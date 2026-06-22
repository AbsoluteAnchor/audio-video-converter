[Audio Video Converter](https://apify.com/lukaskrivka/audio-video-converter?fpr=data)

# Audio & video converter

Flexible and powerful conversion tool using the popular [ffmpeg](https://www.ffmpeg.org/) program.

## Features

- Very flexibile and intelligent with ffmpeg
- Runs fully in cloud (you can convert faster with more resources than you have locally)
- Automatically recognizes your input file format
- Choose wide variety of output formats and custom options

## Current limitations

This converter was just launched so more features and configuration options will come soon.

- All customisation options have to be passed as ffmpeg command line arguments (follow ffmpeg docs)
- Allows only single file conversion per run (you can always spawn more runs at once though)
- You must provide URL to the input file (no direct upload). You can workaround by uploading the file [here](https://apify.com/custom-solutions) and linking to that

## How to run

1. Provide a URL to the input file
2. Select output format
3. Optionally provide any extra custom arguments (usually no need because ffmpeg is super smart)
4. For larger files (100MB+) increase the memory so it runs faster (more memory = more CPU cores)
5. Press run
6. Download the converted file from Key-Value Store of the run (OUTPUT record)