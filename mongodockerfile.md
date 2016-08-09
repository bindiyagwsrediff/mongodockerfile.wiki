############################
#
# Dockerfile for MongoDB
# OS : sles12
# Arch : s390x
#
##########################

# Base image
FROM v8_sles12

# The author
MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

# Install dependencies
RUN zypper install -y wget git tar python-setuptools.noarch

# Install scons from rpm
RUN cd /tmp && wget -O scons-2.3.1-1.noarch.rpm  http://sourceforge.net/projects/scons/files/scons/2.3.1/scons-2.3.1-1.noarch.rpm/download && rpm -i scons-2.3.1-1.noarch.rpm

# Install python-pip from source
RUN cd /tmp && wget -O pip-6.1.1.tar.gz https://pypi.python.org/packages/source/p/pip/pip-6.1.1.tar.gz && tar -xvf pip-6.1.1.tar.gz && cd pip-6.1.1 && python setup.py install

# Clone MongoDB stable version from github
RUN git clone https://github.com/ibmsoe/mongo mongo && cd mongo && git fetch && git checkout v2.6.6-ppc

# Clone v8z source code from github
# Ref: https://github.com/linux-on-ibm-z/docs/wiki/Building-V8-libraries
RUN git clone https://github.com/andrewlow/v8z.git; cd v8z && git checkout 3.14-s390

# Copy v8 Library headers for MongoDB
RUN cp v8z/include/*.h mongo/src/

# Build MongoDB
RUN cd mongo && scons --64 --usev8 --use-system-v8 --disable-warnings-as-errors --opt=off all | tee /mongo_2.6.6_build_all.log

# Install MongoDB binaries to appropriate paths
RUN cd mongo && scons --64 --usev8 --use-system-v8 --disable-warnings-as-errors --opt=off install

# Create directories for db and logs
RUN mkdir /mongo/db /mongo/logs

# Install pymongo from pip : Dependency for mongodb tests
# Note: Do NOT install pymongo3.0+ since 'pymongo.Connection' is deprecated
# RUN pip install https://github.com/mongodb/mongo-python-driver/archive/2.8rc1.tar.gz

# Run tests
# RUN cd mongo && scons --64 --usev8 --use-system-v8 --disable-warnings-as-errors --opt=off smoke --smokedbprefix=/mongo/db | tee /mongo/logs/smokeTests.log
# RUN cd mongo && scons --64 --usev8 --use-system-v8 --disable-warnings-as-errors --opt=off smokeCppUnittests --smokedbprefix=/mongo/db | tee /mongo/logs/smokeCppUnittests.log
# RUN cd mongo && scons --64 --usev8 --use-system-v8 --disable-warnings-as-errors --opt=off smokeJsCore --smokedbprefix=/mongo/db | tee /mongo/logs/smokeJsCoretests.log

# Start MongoDB
CMD /usr/local/bin/mongod --dbpath /mongo/db

# Port for MongoDB
EXPOSE 27017


