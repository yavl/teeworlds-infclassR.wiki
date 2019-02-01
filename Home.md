Welcome to the teeworlds-infclassR wiki!

### Compile with Linux

    sudo apt-get install libicu-dev ibmaxminddb0 libmaxminddb-dev git wget # install required stuff`
    mkdir InfClassR # create dir "InfClassR"`
    cd InfClassR`
    wget https://github.com/matricks/bam/archive/v0.4.0.tar.gz # download bam`
    tar -xzf bam-0.4.0.tar.gz # extract bam`
    cd bam-0.4.0`
    ./make_unix.sh # compile bam`
    cd ..`
    wget https://www.ccoderun.ca/GeoLite2PP/download/geolite2++-0.0.1-2561-amd-64.deb`
    dpkg -i geolite2++-0.0.1-2561-amd-64.deb`
    git clone https://github.com/yavl/teeworlds-infclassR`
    cd teeworlds-infclassR`
    ../bam-0.4.0/bam # compile the infclass server`