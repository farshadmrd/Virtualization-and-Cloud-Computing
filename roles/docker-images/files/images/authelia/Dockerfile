ARG VERSION=4.39.14
FROM authelia/authelia:${VERSION}


# Add authelia-entrypoint for authelia
COPY entrypoint.sh /authelia-entrypoint.sh

RUN chmod +x /authelia-entrypoint.sh

ENTRYPOINT ["/authelia-entrypoint.sh"]