FROM opensearchproject/opensearch:2.19.0

# Installation of REQUIRED plugins for Adobe Commerce / Magento
RUN /usr/share/opensearch/bin/opensearch-plugin install analysis-icu && \
    /usr/share/opensearch/bin/opensearch-plugin install analysis-phonetic