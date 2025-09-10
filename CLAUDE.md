# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a system design learning repository focused on search technologies, particularly Elasticsearch and Kibana. The repository contains documentation, setup procedures, and learning materials for understanding distributed search systems.

## Repository Structure

- `elastic_search/` - Contains Elasticsearch and Kibana setup documentation and learning materials
- `.claude/` - Claude Code configuration files

## Key Documentation

- `elastic_search/elasticsearch_kibana_setup_sop.md` - Complete setup guide for Elasticsearch and Kibana on Mac, including:
  - Multiple installation methods (Homebrew, Docker, manual)
  - Index creation and document management
  - Query examples and aggregations
  - Development workflow using Kibana Dev Tools

## Development Environment

This repository primarily contains documentation and learning materials rather than executable code. The main development activities involve:

1. **Elasticsearch/Kibana Setup**: Follow the SOP in `elastic_search/elasticsearch_kibana_setup_sop.md`
2. **Testing Queries**: Use Kibana Dev Tools Console at http://localhost:5601
3. **Elasticsearch API**: Available at http://localhost:9200

## Common Elasticsearch Commands

The setup guide provides examples for:
- Creating indices with custom mappings
- Adding documents via POST requests
- Running search queries (match, term, range)
- Performing aggregations
- Index and document cleanup

When working with this repository, focus on understanding distributed search concepts and hands-on experimentation with Elasticsearch APIs through Kibana's interface.