FROM quay.io/pypa/manylinux_2_28_aarch64

# System dependencies
RUN yum install -y openssh-clients zip git

# Install pyenv dependencies
RUN yum install -y gcc make zlib-devel bzip2-devel readline-devel \
    sqlite-devel openssl-devel libffi-devel xz-devel

# Install pyenv
ENV PYENV_ROOT="/root/.pyenv"
ENV PATH="$PYENV_ROOT/bin:$PYENV_ROOT/shims:$PATH"
RUN curl https://pyenv.run | bash

# Install Python 3.13 with --enable-shared (required for PyInstaller)
RUN PYTHON_CONFIGURE_OPTS="--enable-shared" pyenv install 3.13 && \
    pyenv global 3.13

# Pre-install Python packages (public packages only)
RUN pip install --upgrade pip && \
    pip install \
    plotink==1.14.0 \
    ink-extensions==2.2.0 \
    lxml==5.3.0 \
    "pyclipper>=1.4.0" \
    "pyinstaller>=6.11" \
    "pyinstaller-hooks-contrib>=2024.0" \
    certifi==2023.7.22 \
    chardet==3.0.4 \
    charset-normalizer==3.2.0 \
    idna==2.8 \
    "packaging>=22.0" \
    pyserial==3.5 \
    requests==2.31.0 \
    tqdm==4.64.1 \
    urllib3==1.26.18 \
    cython==3.0.10 \
    scikit-build-core==0.9.5

# Set working directory
WORKDIR /work
