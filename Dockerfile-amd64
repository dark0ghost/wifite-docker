FROM --platform=linux/amd64 parrotsec/core:rolling

LABEL authors="https://www.oda-alexandre.com"
LABEL authors="https://dark0ghost.github.io/"

ENV USER=wifite
ENV HOME=/home/${USER}
ENV DEBIAN_FRONTEND=noninteractive

RUN echo -e '\033[36;1m ******* update info ******** \033[0m' && parrot-upgrade

RUN echo -e '\033[36;1m ******* INSTALL BASE PACKAGES ******** \033[0m' && \
    apt update && apt install --no-install-recommends -y \
    ca-certificates \
    apt-transport-https \
    gnupg \
    dirmngr \
    xz-utils \
    sudo \
    python3 \
    python3-pip \
    git \
    curl \
    make \
    gcc \
    wget \
    build-essential \
    pkg-config && \
    rm -rf /var/lib/apt/lists/*

RUN echo -e '\033[36;1m ******* ADD KALI REPOSITORY ******** \033[0m' && \
    echo 'deb https://http.kali.org/kali kali-rolling main contrib non-free non-free-firmware' > /etc/apt/sources.list.d/kali.list && \
    echo 'deb-src https://http.kali.org/kali kali-rolling main contrib non-free non-free-firmware' >> /etc/apt/sources.list.d/kali.list && \
    wget -q -O - https://archive.kali.org/archive-key.asc | gpg --dearmor > /etc/apt/trusted.gpg.d/kali-archive-keyring.gpg

RUN echo -e '\033[36;1m ******* UPDATE & INSTALL WIFI TOOLS ******** \033[0m' && \
    apt update && apt install -y \
    net-tools \
    kmod \
    ieee-data \
    libcurl4-openssl-dev \
    zlib1g-dev \
    libcom-err2 \
    libcurl4 \
    liberror-perl \
    libkmod2 \
    libpcap-dev \
    libpci3 \
    libpcre2-8-0 \
    libssl-dev \
    pciutils \
    sqlite3 \
    aircrack-ng \
    pixiewps \
    bully \
    hashcat \
    reaver \
    cowpatty \
    tshark \
    macchanger \
    wifite \
    iw \
    wireless-tools \
    rfkill \
    ethtool && \
    rm -rf /var/lib/apt/lists/*

RUN echo -e '\033[36;1m ******* INSTALL HCXTOOLS (latest release) ******** \033[0m' && \
    HCXTOOLS_VERSION=$(curl -s https://api.github.com/repos/ZerBea/hcxtools/releases/latest | grep '"tag_name"' | cut -d'"' -f4) && \
    git clone --branch ${HCXTOOLS_VERSION} --depth 1 https://github.com/ZerBea/hcxtools.git && \
    cd hcxtools && \
    make -j$(nproc) && make install -j$(nproc) && \
    cd .. && rm -rf hcxtools

RUN echo -e '\033[36;1m ******* INSTALL HCXDUMPTOOL (latest release) ******** \033[0m' && \
    HCXDUMPTOOL_VERSION=$(curl -s https://api.github.com/repos/ZerBea/hcxdumptool/releases/latest | grep '"tag_name"' | cut -d'"' -f4) && \
    git clone --branch ${HCXDUMPTOOL_VERSION} --depth 1 https://github.com/ZerBea/hcxdumptool.git && \
    cd hcxdumptool && \
    make -j$(nproc) && make install -j$(nproc) && \
    cd .. && rm -rf hcxdumptool

RUN echo -e '\033[36;1m ******* UPDATE OUI DATABASE ******** \033[0m' && \
    airodump-ng-oui-update || true

RUN echo -e '\033[36;1m ******* CLEANING ******** \033[0m' && \
    apt --purge autoremove -y \
    wget \
    make \
    gcc \
    build-essential \
    pkg-config && \
    apt clean && \
    rm -rf /var/lib/apt/lists/* /root/.cache /tmp/* /var/tmp/*

RUN echo -e '\033[36;1m ******* ADD USER ******** \033[0m' && \
    useradd -d ${HOME} -m ${USER} && \
    passwd -d ${USER} && \
    adduser ${USER} sudo

USER ${USER}
WORKDIR ${HOME}

CMD ["/bin/bash"]