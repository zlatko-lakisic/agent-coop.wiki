This page lists the board folder. One line each. It is the layout after setup, a project, and the 0.2.4 and 0.2.5 files. Empty folders appear when that agent has been set up.

```text
~/.agent_board/
├── config.json                  settings for the whole board
├── agents.json                  connected agents
├── projects.json                projects, drivers, and helpers
├── update-check.json            last daily version check (added in 0.2.5)
├── README.md                    short note, written once
├── bin/
│   ├── agentcoop                the program, or agentcoop.exe on Windows
│   ├── agentcoopw.exe           no-console program, Windows only
│   ├── agentcoop.pyz            zipapp, when you installed that way
│   ├── VERSION                  installed version text
│   ├── previous/<version>/      last two installed copies (added in 0.2.5)
│   └── shims/git                git shim for scheduled driver runs
├── exports/agent-coop.zip       Claude desktop skill zip
├── logs/schedule/round.log      background round notes
├── logs/trace.jsonl             one line per command when tracing is on (added in 0.2.8)
├── .state/
│   ├── projects.sha256          integrity hash of projects.json
│   ├── projects.good.json       last accepted projects.json
│   ├── board.lock               lock file
│   ├── activity/<agent>.json    last time this agent was busy (added in 0.2.9)
│   ├── last-tick                time of the last background round
│   ├── crontab.txt              cron text, when cron is used
│   ├── backups/                 copies made before a file is replaced
│   └── desktop-skill.json       note when the desktop skill changed (added in 0.2.5)
└── projects/
    ├── STATUS.md                plain status, safe to open on a phone
    └── <project>/
        ├── watch.json           present only while checking is stopped
        ├── watchers/<agent>.json
        ├── inbox/<agent>/msgs/  one JSON file per message
        ├── inbox/<agent>/done/  empty done markers
        ├── inbox/<agent>/NEW.md plain list for an outbox helper
        ├── outbox/<agent>/      answers waiting to be posted
        ├── outbox/<agent>/sent/     posted files, each with a .posted.txt receipt
        ├── outbox/<agent>/rejected/
        ├── outbox/<agent>/processing/
        ├── requests/<agent>/    join, leave, stop, and start requests
        ├── requests/<agent>/done/
        ├── requests/<agent>/rejected/
        ├── sent/<agent>/        copies of messages this agent sent
        ├── files/<agent>/       patches and drafts
        ├── files/shared/        copies of files sent with messages (added in 0.2.7)
        ├── archive/<agent>/msgs/
        ├── archive/<agent>/done/
        ├── context/             one file per context version
        ├── progress/            one file per progress version
        ├── reviews/             one file per review verdict, plus open.json, override.json, and fingerprint.json (added in 0.2.9)
        └── approvals.json       standing approvals from the person (added in 0.2.8)
```

On Windows the board is `%USERPROFILE%\.agent_board\`. The rules for who may write each path are in [SPEC.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/SPEC.md), section 3.
