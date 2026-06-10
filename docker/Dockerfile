FROM ubuntu:22.04

RUN apt update && \
    apt install -y openssh-server python3 sudo && \
    mkdir -p /run/sshd && \
    echo 'root:ansible123' | chpasswd && \
    useradd -m -s /bin/bash deploy && \
    echo 'deploy:deploy123' | chpasswd && \
    echo "deploy ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers && \
    sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config

RUN mkdir -p /root/.ssh /home/deploy/.ssh && \
    chmod 700 /root/.ssh /home/deploy/.ssh

COPY authorized_keys /root/.ssh/authorized_keys

RUN cp /root/.ssh/authorized_keys /home/deploy/.ssh/authorized_keys && \
    chmod 600 /root/.ssh/authorized_keys /home/deploy/.ssh/authorized_keys && \
    chown -R deploy:deploy /home/deploy/.ssh

EXPOSE 22
CMD ["/usr/sbin/sshd", "-D"]
