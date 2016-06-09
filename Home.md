Instructions for building linaro on OSX (WIP)

    brew install bash
    brew install autogen
    brew install dejagnu
    brew install coreutils
    brew install gcc
    brew install gawk
 
    git clone https://github.com/manuelnaranjo/abe-osx.git abe

    # from crostoolWorks
    DMGSIZE="20g"
    DMGOUT="disk.dmg"
    MPOINT="build"
    PKNAME="linaro"
    mkdir -p ${MPOINT} 
    hdiutil create ${DMGOUT} -ov -volname "${PKNAME}" -fs "Case-sensitive Journaled HFS+" -type UDIF -size "${DMGSIZE}"
    hdiutil attach -mountpoint ${MPOINT} ${DMGOUT}

    cd ${MPOINT}

    # temporarily mess with my system
    /usr/local/bin/bash ../abe/osx-prepare.sh
    /usr/local/bin/bash ../abe/configure --with-fileserver=148.251.136.42 --with-remote-snapshots=/snapshots-ref
    /usr/local/bin/bash ../abe/abe.sh --target arm-linux-gnueabihf --build all

    # revert my system
    /usr/local/bin/bash ../abe/osx-cleanup.sh
