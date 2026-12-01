# pg-backup: pg_dump -Fc of every AZTDP database + pg_dumpall --globals-only on a
# schedule. Built from the same postgres major/digest as the database so the dump
# tools always match the server. Runs as the unprivileged postgres user (uid 70).
FROM postgres:19-alpine@sha256:cac45fb483caee3668946088a1c0532db89d5285c28dbfeac889b4068296e06f

COPY --chmod=0555 backup.sh backup-loop.sh healthcheck.sh /
# /backups is created here so the named volume mounted on it inherits postgres ownership.
RUN mkdir -p /backups && chown postgres:postgres /backups

USER postgres
HEALTHCHECK --interval=60s --timeout=5s --start-period=120s --retries=3 CMD ["/healthcheck.sh"]
ENTRYPOINT ["/backup-loop.sh"]
