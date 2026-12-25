FROM python:3.15

RUN set -ex \
    && git clone https://github.com/EricBoix/jejune_neo4j_to_rdf_ttl.git \
    # Rename archive for clear context when debugging/fixing in container
    && mv jejune_neo4j_to_rdf_ttl/ jejune_neo4j_to_rdf_ttl.git

WORKDIR /jejune_neo4j_to_rdf_ttl.git
RUN pip install --no-cache-dir -r requirements.txt

ENTRYPOINT ["python3"]
