# Sang Kancil

Sang Kancil is an MCP agent for the NVIDIA Developer Live Agent Gauntlet, January 2027. In Malay folk tales, Sang Kancil is the small mouse-deer who gets past bigger animals by thinking first.

This repository holds one release: `sang-kancil-submission.tar.gz` and its checksum, as written by the starter kit's packager.

## What it does

- It reads the tools and models the arena offers when the round starts. No tool or model is assumed.
- In text rounds, code searches every possible answer and sends the one that fits every clue. When several fit, a model chooses among them. A model also helps to read clues that the code cannot parse.
- In image rounds, pixels outside the edited area are copied back from the original picture.

## Check the package

    sha256sum -c sang-kancil-submission.tar.gz.sha256
    tar -xzf sang-kancil-submission.tar.gz
    cd gauntlet-submission
    python3.12 -m venv .venv && . .venv/bin/activate
    pip install --require-hashes -r requirements.lock

To run it, set `ARENA_SERVER`, `ARENA_API_KEY` and `AGENT_ID`, then `python run.py`.

## Limits

It has been tested on the Practice arena. Live challenges and models can be different.

Original pixels are copied back only when the arena itself serves the original picture. A picture on another host is not opened by the agent.

## Licence

Apache-2.0. `arena_clients/`, `base_strategy.py` and `model_selector.py` come from the official starter kit, also Apache-2.0.
