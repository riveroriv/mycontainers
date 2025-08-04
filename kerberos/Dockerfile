FROM debian:bookworm

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y krb5-kdc krb5-admin-server vim

# Copiar configuraciones
COPY krb5.conf /etc/krb5.conf
COPY kdc.conf /etc/krb5kdc/kdc.conf
COPY kadm5.acl /etc/krb5kdc/kadm5.acl

# Inicializa la base de datos
RUN /usr/sbin/kdb5_util create -s -P adminpassword

# Agrega usuario admin
RUN kadmin.local -q "addprinc -pw adminpassword admin/admin"

# Exponer puertos
EXPOSE 88/udp 88/tcp 749/tcp

CMD ["/usr/sbin/krb5kdc", "-n"]
