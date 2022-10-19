# 18/20/2022: Ubuntu-20.04

Hitherto, the project has been based on Ubuntu-18.04 LTS.  While it is still supported, my image AV shows vulnerabilities in supporting software; furthermore, support ends in Spring 2023 so now feels like a good time to migrate.

The 'dev' branch is now based upon Ubuntu-20.04 LTS. I won't be hanging around too long; if it's working on my box at the beginning of November 2022, I'll pull that to master and consequently the mainstream `latest` Docker tag.

For reference: I'm using Amazon's ECR Image Scanner.  It's virtually free - certainly free-er than Docker's own - and integrates nicely with my CI, which is AWS Code Pipeline.