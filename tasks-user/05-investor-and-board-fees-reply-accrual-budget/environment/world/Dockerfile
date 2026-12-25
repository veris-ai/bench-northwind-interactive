FROM ghcr.io/veris-ai/bench-northwind/bundle@sha256:87cfed5a1f95e771fa8c4ed79d6ba98148c8760e3fc68ebf00f129bdd93b0e73
COPY baseline/ /baseline/
COPY blobs/ /veris/blobs/
ENV VERIS_BLOB_REMOTE=file:///veris/blobs \
    VERIS_ENVIRONMENT_ID=dyj8ymungaflidp2a74ha7i3n \
    VERIS_BUNDLE_SERVICES=hubspot:6200,microsoft-graph:6201,microsoft-identity:6202,xero:6203 \
    SANDBOX_ID=world \
    VERIS_DATA_PLANE_CONTROL=off \
    VERIS_CONTROL_SPLIT=on \
    VERIS_CONTROL_HOST=127.0.0.1 \
    VERIS_SANDBOX_SECRET=200bcf0f78e485eb2b4a03aee9f30212a0cb699a45c37459b797925a26de99ba \
    MICROSOFT_IDENTITY_BASE=http://127.0.0.1:6202
# Added by the Veris Bench Harbor exporter.
COPY harbor_collect.py /veris/harbor_collect.py
ENV VERIS_WORLD_START="2017-02-15T09:30:00Z"
