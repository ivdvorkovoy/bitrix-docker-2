FROM node:10 AS build

WORKDIR /opt

COPY ./dockerize/push-pull/push-server-0.2.2.tgz /opt/push-server-0.2.2.tgz
RUN npm install --production ./push-server-0.2.2.tgz \
    && rm /opt/push-server-0.2.2.tgz

FROM node:10-alpine

RUN apk update && apk add \
    sudo \
    bash \
    supervisor \
    && rm -rf /var/cache/apk/*

COPY ./dockerize/push-pull/config /etc/push-server
COPY ./dockerize/push-pull/sysconfig /etc/sysconfig
COPY ./dockerize/push-pull/start /usr/local/bin/start
COPY ./dockerize/push-pull/supervisor/supervisord.conf /etc/supervisor/conf.d/supervisord.conf

COPY --from=build /opt/node_modules/push-server /opt/push-server
COPY --from=build /opt/node_modules/push-server/etc/init.d/push-server-multi /usr/local/bin/push-server-multi
COPY --from=build /opt/node_modules/push-server/logs /var/log/push-server
COPY --from=build /lib/lsb/init-functions /lib/lsb/init-functions

RUN chmod u+x /usr/local/bin/start \
        && chown -R node:node /var/log/push-server &&\
        chown -R node:node /opt/push-server && \
        chown -R node:node /etc/push-server

WORKDIR /opt/push-server

CMD ["/usr/local/bin/start"]