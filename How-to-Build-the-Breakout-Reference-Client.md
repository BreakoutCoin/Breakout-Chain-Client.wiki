Here's a script that can do it:

    #! /usr/bin/env bash

    #############
    # Edit these
    #############

    COIN="breakout"
    GIT_USER="BreakoutCoin"
    GIT_REPO="Breakout-Chain-Client"
    GIT_BRANCH="master"
    PROGRAM="breakoutd"

    CORES="2"

    BOOSTR=1
    BOOSTS=65
    BOOSTM=1

    GIT_URL="https://github.com/${GIT_USER}/${GIT_REPO}.git"

    ##################################
    # No need to edit below this line
    ##################################

    DEPS="${HOME}"/Deps
    COIN_DIR="${DEPS}"/"${COIN}"


    BOOSTP="${BOOSTR}"_"${BOOSTS}"_"${BOOSTM}"
    BOOSTV="${BOOSTR}"."${BOOSTS}"."${BOOSTM}"
    BOOST_BUILD_DIR=build-"${COIN}"
    BOOST_ROOT="${DEPS}"/boost/boost-"${COIN}"
    BOOST_SOURCE_DIR="${DEPS}"/boost/boost_"${BOOSTP}"

    mkdir -p "${DEPS}"/boost
    cd "${DEPS}"/boost
    wget https://sourceforge.net/projects/boost/files/boost/"${BOOSTV}"/boost_"${BOOSTP}".tar.bz2
    tar xvf boost_"${BOOSTP}".tar.bz2
    mkdir -p "${BOOST_ROOT}"
    cd "${BOOST_SOURCE_DIR}"
    ./bootstrap.sh
    ./b2 -j "${CORES}" --prefix="${BOOST_ROOT}" --build-dir="${BOOST_BUILD_DIR}" link=static install

    mkdir -p "${COIN_DIR}"
    cd "${COIN_DIR}"
    git clone "${GIT_URL}" "${GIT_REPO}"
    cd "${GIT_REPO}"/src
    git checkout "${GIT_BRANCH}"
    export BOOST_LIB_PATH="${BOOST_ROOT}"/lib
    export BOOST_INCLUDE_PATH="${BOOST_ROOT}"/include
    export BOOST_LIB_SUFFIX=
    make -j "${CORES}" -f makefile.unix
    sudo cp "${PROGRAM}" /usr/local/bin/"${PROGRAM}"