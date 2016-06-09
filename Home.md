Instructions for building linaro on OSX (WIP)

    brew install bash
    brew install autogen
    brew install dejagnu
    brew install coreutils

    cp $(find /usr/local -name git-new-workdir) /usr/local/bin/
    cp `which gmd5sum` /usr/local/bin/md5sum
    cp `which greadlink` /usr/local/bin/readlink
    cp `which gtest` /usr/local/bin/test
    cp `which gsed` /usr/local/bin/sed
    cp `which gcut` /usr/local/bin/cut

    git clone https://github.com/manuelnaranjo/abe-osx.git abe

    # from crostoolWorks
    DMGSIZE="20g"
    DMGOUT="disk.dmg"
    MPOINT="build"
    PKNAME="linaro"
    mkdir -p ${MPOINT} 
    hdiutil create ${DMGOUT} -ov -volname "${PKNAME}" -fs "Case-sensitive Journaled HFS+" -type UDIF -size "${DMGSIZE}"
    hdiutil attach -mountpoint ${MPOINT} ${DMGOUT}

    mkdir build
    cd build
    /usr/local/bin/bash ../abe/configure --with-fileserver=148.251.136.42 --with-remote-snapshots=/snapshots-ref
    /usr/local/bin/bash ../abe/abe.sh --target arm-linux-gnueabihf --build all

