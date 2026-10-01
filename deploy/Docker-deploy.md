# 🐳 Deploy AIKON using Docker

---

## Table of contents

1. [Machine setup](https://github.com/Aikon-platform/aikon/wiki/Docker-1-Machine-setup) describes how to setup your machine
2. [Deploy](https://github.com/Aikon-platform/aikon/wiki/Docker-2-Deploy) describes the process to get an AIKON instance running
3. [Docker structure](https://github.com/Aikon-platform/aikon/wiki/Docker-3-Docker-structure) describes the insides of our AIKON's Docker setup
4. [Tips, tricks, troubleshooting](https://github.com/Aikon-platform/aikon/wiki/Docker-4-Tips-Tricks-Troubleshooting) presents some tips, tricks and troubleshooting for frequent errors

See also: [branch management and workflow](https://github.com/Aikon-platform/aikon/wiki/Branch-Workflow)

✅ Once everything is set up, only [***the Deploy section***](https://github.com/Aikon-platform/aikon/wiki/Docker-2-Deploy) is the most relevant for deploying the application.

---

## Docker structure

Docker is located in the [`docker/`](https://github.com/Aikon-platform/aikon/tree/main/docker) folder:

```
docker/
├── compose.dev.yml        # dev config
├── compose.local.yml      # fully dockerized localhost config
├── compose.prod.yml       # prod-specific config
├── compose.yml            # base docker config
├── scripts                # utils
└── web                    # django webapp docker stuff 
    ├── Dockerfile         # webapp dockerfile 
    ├── manage.sh          # dockerized webapp pre-startup script
    ├── nginx*             # several different nginx templates
    └── supervisord.conf   # supervisord process mgmt, used to run the app
```

There are 2 extra Dockerfiles:
- [`front/annotations/Dockerfile-aiiinotate`](https://github.com/Aikon-platform/aikon/blob/main/front/annotations/Dockerfile-aiiinotate): 
    a dockerized instance of [aiiinotate](github.com/Aikon-platform/aiiinotate/tree/main), a IIIF annotation server
- [`front/annotations/Dockerfile-mirador`](https://github.com/Aikon-platform/aikon/blob/main/front/annotations/Dockerfile-mirador): a dockerized instance of Mirador, a web IIIF viewer

