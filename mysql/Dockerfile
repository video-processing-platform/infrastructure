# infrastructure/mysql/Dockerfile
FROM mysql:8.0.36

LABEL maintainer="Ali Marzban <ali.marzban.2001@gmail.com>"

ARG TZ=UTC
ENV TZ=${TZ}

# timezone
RUN ln -snf /usr/share/zoneinfo/${TZ} /etc/localtime \
 && echo ${TZ} > /etc/timezone

# copy production my.cnf
COPY infrastructure/mysql/my.cnf /etc/mysql/conf.d/my.cnf
RUN chmod 0644 /etc/mysql/conf.d/my.cnf

EXPOSE 3306

# do NOT change ownership of /var/lib/mysql here
