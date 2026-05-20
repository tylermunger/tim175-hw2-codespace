<!-- system-authored: 2026-05-20 -->
# TIM175 HW2 on GitHub Codespaces

Use this if the HW2 stack will not run on your own machine. A Codespace is a Linux
machine GitHub runs in the cloud; you work in it through your browser. It has
enough memory for the full stack.

Once the stack is up, `HW2_Setup_Guide.md` applies unchanged except for reaching
the web UIs (see below).

## Requirements

A free GitHub account. No payment, no plan upgrade.

## Start the Codespace

1. Click the green **Code** button, then the **Codespaces** tab, then **Create
   codespace on main**.
2. GitHub provisions a 4-core / 16 GB machine. The first build takes 2-3 minutes.
3. When the editor opens, you are inside the Codespace. The bottom panel is a
   terminal.

## Start the stack

In the terminal:

```
docker compose up -d
```

The first run pulls images (3-5 minutes). Then:

```
docker compose ps
```

Expect 18 services `Up`, most `healthy`. Confirm one responds:

```
docker compose exec etl curl http://tickets-service:8010/api/v1/health
```

## Reaching the web UIs

`localhost` in your own browser will not reach the stack; it runs on the cloud
machine. Use the **PORTS** tab in the bottom panel:

1. Find the row for the service: Metabase (3000), Airflow (8090), RabbitMQ (15672).
2. Click the globe icon to open it in a browser tab.

Use that URL wherever `HW2_Setup_Guide.md` says `http://localhost:<port>` for a web
UI. Logins are unchanged.

Terminal commands do not change. `curl http://localhost:<port>` and `docker
compose exec` work as written, including the Problem 2.4 PATCH.

## Stopping and resuming

The Codespace pauses after 30 minutes idle; your work and the stack's state are
saved. Reopen it from **Code > Codespaces** and run `docker compose start`.

## Cost

A free GitHub account includes 120 core-hours of Codespaces per month. HW2 uses
well under that. You are not billed unless you raise a spending limit, which
defaults to zero.

## Troubleshooting

- **A service is `unhealthy`:** wait a minute, re-check `docker compose ps`.
  Airflow is the slowest to start.
- **`docker compose exec` fails:** the stack is not up. Run `docker compose up -d`.
- **Stack unstable or a container keeps dying:** delete the Codespace and create a
  new one on the 8-core machine (**Code > Codespaces > "..." > New with options**).
- **Anything else:** email the instructor with `docker compose ps` output and
  `docker compose logs <service>` for the failing container.
