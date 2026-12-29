# Compile .whl for offline linux server with glibc=2.17 and python=3.12
FROM quay.io/pypa/manylinux2014_x86_64

# ---------- 1. 阿里云 CentOS Vault 源（替代已失效的官方源） ----------
RUN mkdir -p /etc/yum.repos.d/backup && \
    mv /etc/yum.repos.d/*.repo /etc/yum.repos.d/backup/ 2>/dev/null || true

RUN cat > /etc/yum.repos.d/CentOS-Vault.repo <<'EOF'
[base]
name=CentOS-7.9.2009 - Base - Aliyun Vault
baseurl=https://mirrors.aliyun.com/centos-vault/7.9.2009/os/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://mirrors.aliyun.com/centos-vault/RPM-GPG-KEY-CentOS-7

[updates]
name=CentOS-7.9.2009 - Updates - Aliyun Vault
baseurl=https://mirrors.aliyun.com/centos-vault/7.9.2009/updates/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://mirrors.aliyun.com/centos-vault/RPM-GPG-KEY-CentOS-7

[extras]
name=CentOS-7.9.2009 - Extras - Aliyun Vault
baseurl=https://mirrors.aliyun.com/centos-vault/7.9.2009/extras/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://mirrors.aliyun.com/centos-vault/RPM-GPG-KEY-CentOS-7
EOF

# ---------- 2. SCLo 源（用于 devtoolset-11），同样使用 vault 归档路径 ----------
RUN cat > /etc/yum.repos.d/CentOS-SCLo.repo <<'EOF'
[centos-sclo-rh]
name=CentOS-7 - SCLo rh
baseurl=https://mirrors.aliyun.com/centos-vault/7.9.2009/sclo/$basearch/rh/
gpgcheck=1
enabled=1
gpgkey=https://mirrors.aliyun.com/centos-vault/RPM-GPG-KEY-CentOS-SIG-SCLo

[centos-sclo-sclo]
name=CentOS-7 - SCLo sclo
baseurl=https://mirrors.aliyun.com/centos-vault/7.9.2009/sclo/$basearch/sclo/
gpgcheck=1
enabled=1
gpgkey=https://mirrors.aliyun.com/centos-vault/RPM-GPG-KEY-CentOS-SIG-SCLo
EOF

# ---------- 3. 安装 GCC 11 工具链 ----------
RUN yum clean all && \
    yum makecache && \
    yum install -y \
        devtoolset-11-gcc \
        devtoolset-11-gcc-c++ \
        devtoolset-11-binutils \
    && yum clean all

# ---------- 4. 配置 pip 国内源（阿里云） ----------
RUN mkdir -p /root/.pip && \
    cat > /root/.pip/pip.conf <<'EOF'
[global]
index-url = http://mirrors.aliyun.com/pypi/simple/
trusted-host = mirrors.aliyun.com
EOF

# ---------- 5. 环境变量：Python 3.12 + devtoolset-11 ----------
ENV PATH="/opt/python/cp312-cp312/bin:/opt/rh/devtoolset-11/root/usr/bin:${PATH}"
ENV CC=/opt/rh/devtoolset-11/root/usr/bin/gcc
ENV CXX=/opt/rh/devtoolset-11/root/usr/bin/g++
ENV CMAKE_GENERATOR=Ninja

# ---------- 6. 安装 Python 侧构建工具（含 patchelf、ninja） ----------
RUN /opt/python/cp312-cp312/bin/pip install --upgrade pip setuptools wheel && \
    /opt/python/cp312-cp312/bin/pip install \
        patchelf \
        ninja \
        cmake \
        nanobind \
        auditwheel \
        setuptools-scm \
        pybind11 \
        "numpy==2.2.3" \
        # "numpy==1.26.4"

# ---------- 7. 自检 ----------
RUN gcc --version && g++ --version && ninja --version && \
    patchelf --version && \
    /opt/python/cp312-cp312/bin/python3.12 --version