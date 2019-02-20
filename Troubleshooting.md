# Debug with local matrix server
## The idea

The idea is:
+ do not flood public servers
+ do not get banned from public servers
+ get additional debug info from local servers

Current implementation example is using docker containers.

## The implementation
1. Install *synapse* and additionally *riot-web* as docker containers for example:
+ [matrixdotorg/synapse](https://hub.docker.com/r/matrixdotorg/synapse/)
+ [avhost/docker-matrix-riot](https://hub.docker.com/r/avhost/docker-matrix-riot)

2. Select hostnames, like: `synapse.docker` and `riot.docker`

3. Issue local CA certs and add them to trusted. Inspiration source: [archlinux forum post "Can I trust self-signed SSL certificate?"](https://bbs.archlinux.org/viewtopic.php?pid=1776753#p1776753)
additionally change configs or cert filenames

For example, I've created `/.../testriot/` directory with two subdirs `riot` and `synapse`, where I have start scripts:

    ├── testriot
        ├── issueca.sh
        ├── issuecert.conf
        ├── riot
        │   ├── config.json
        │   ├── issuecert_riot.sh
        │   ├── riot.im.conf
        │   └── start_riot.sh
        └── synapse
            ├── issuecert.conf
            ├── issuecert_synapse.sh
            ├── start_synapse.sh

### Content example :

#### testriot directory

  `cat issueca.sh && echo "EOF"`:

    #!/usr/bin/env bash
    set -eu
    org=localhost-ca

    sudo trust anchor --remove ca.crt || true

    openssl genpkey -algorithm RSA -out ca.key
    openssl req -x509 -key ca.key -out ca.crt \
        -subj "/CN=$org/O=$org"

    sudo trust anchor ca.crt 
    cp ca.crt synapse/ 
    cp ca.crt riot/
    cp ca.key synapse/ 
    cp ca.key riot/
    cp issuecert.conf synapse/ 
    cp issuecert.conf riot/ 
    EOF

  `cat issuecert.conf && echo "EOF"`:

    [v3_req]
    basicConstraints = CA:FALSE \
    [v3_ca]
    subjectKeyIdentifier = hash \
    authorityKeyIdentifier = keyid,issuer \
    subjectAltName = DNS:synapse.docker
    EOF

#### testriot/synapse directory

  `cat synapse/issuecert_synapse.sh && echo "EOF"`:
   
    #!/usr/bin/env bash
    set -eu
    org=localhost-ca
    domain=synapse.docker

    openssl genpkey -algorithm RSA -out "$domain".tls.key
    openssl req -new -key "$domain".tls.key -out "$domain".csr \
        -subj "/CN=$domain/O=$org"

    openssl x509 -req -in "$domain".csr -days 365 -out "$domain".tls.crt \
        -CA ca.crt -CAkey ca.key -CAcreateserial \
        -extfile issuecert.conf
    EOF
    
  `cat synapse/start_synapse.sh && echo "EOF"` (don't forget to change `/path/to/testriot` to real path):
    
    docker run \
        --name synapse \
        -v /path/to/testriot/synapse:/data \
        -e SYNAPSE_SERVER_NAME=synapse.docker \
        -e SYNAPSE_REPORT_STATS=no \
        -e SYNAPSE_ENABLE_REGISTRATION=yes \
        matrixdotorg/synapse:latest
    EOF

#### testriot/riot directory

  `cat riot/issuecert_riot.sh && echo "EOF"`:

    #!/usr/bin/env bash
    set -eu
    org=localhost-ca
    domain=riot.docker

    openssl genpkey -algorithm RSA -out "$domain".tls.key
    openssl req -new -key "$domain".tls.key -out "$domain".csr \
        -subj "/CN=$domain/O=$org"

    openssl x509 -req -in "$domain".csr -days 365 -out "$domain".tls.crt \
        -CA ca.crt -CAkey ca.key -CAcreateserial \
        -extfile issuecert.conf
    EOF
  
  `cat riot/riot.im.conf && echo "EOF"`:

    -p 8765
    -A 0.0.0.0
    -c 3500
    --ssl
    --cert /data/riot.docker.tls.crt
    --key /data/riot.docker.tls.key
    EOF

  `config.json` is from [riot web repo sample](https://raw.githubusercontent.com/vector-im/riot-web/master/config.sample.json)
  `cat riot/config.json && echo "EOF"`:

    {
        "default_hs_url": "https://172.17.0.2:8448",
        "default_is_url": "https://vector.im",
        "brand": "Riot-telepathy-testing",
        ...

  `cat riot/start_riot.sh && echo "EOF"` (don't forget to change `/path/to/testriot` to real path):
  
    docker run --name riot -v /path/to/testriot/riot:/data avhost/docker-matrix-riot
    EOF

#### testriot directory after executing `issueca.sh`, `synapse/issuecert_synapse.sh`, `riot/issuecert_riot.sh` and stated docker containers (via initial `start_riot.sh` and `start_synapse.sh` sripts or by name after that):

    ├── testriot
        ├── ca.crt
        ├── ca.key
        ├── issueca.sh
        ├── issuecert.conf
        ├── riot
        │   ├── ca.crt
        │   ├── ca.key
        │   ├── ca.srl
        │   ├── config.json
        │   ├── issuecert.conf
        │   ├── issuecert_riot.sh
        │   ├── riot.docker.csr
        │   ├── riot.docker.tls.crt
        │   ├── riot.docker.tls.key
        │   ├── riot.im.conf
        │   └── start_riot.sh
        └── synapse
            ├── ca.crt
            ├── ca.key
            ├── ca.srl
            ├── homeserver.db
            ├── issuecert.conf
            ├── issuecert_synapse.sh
            ├── media
            ├── start_synapse.sh
            ├── synapse.docker.csr
            ├── synapse.docker.macaroon.key
            ├── synapse.docker.registration.key
            ├── synapse.docker.signing.key
            ├── synapse.docker.tls.crt
            ├── synapse.docker.tls.key
            └── uploads


4. Determite defined host names and docker addresses (for both synapse and riot) and add them to `/etc/hosts`:

```
    172.17.0.2 synapse.docker
    172.17.0.3 riot.docker
```

5. Refresh CA in case of changes/problems: `# update-ca-trust extract`

6. Open https://riot.docker:8765/ and create accounts and chat rooms. For example, `mrtelepathytester` and `mrtelepathytester2`.

7. create account for telepathy-tank: ` mc-tool add tank/matrix matrixdocker string:account=mrtelepathytester string:user=mrtelepathytester string:password=mrtelepathytester string:server=https://synapse.docker:8448/ string:device=telepathy-tank-dev`

8. enjoy your testing