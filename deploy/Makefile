PROJECT_ROOT := $(realpath $(dir $(firstword $(MAKEFILE_LIST)))/..)
COMPOSE_FILE := $(dir $(firstword $(MAKEFILE_LIST)))docker-compose.yml

.PHONY: build up down logs restart

build:
	$(MAKE) -C $(PROJECT_ROOT) local-trt

up: build
	docker compose -f $(COMPOSE_FILE) up -d

down:
	docker compose -f $(COMPOSE_FILE) down

logs:
	docker compose -f $(COMPOSE_FILE) logs -f

restart: down up
