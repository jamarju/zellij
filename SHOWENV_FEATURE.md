# Environment Variable Tracking Feature (showenv)

## Overview

This feature implements environment variable tracking at the session level, similar to tmux's `update-environment` feature. It solves the common issue with SSH agents and X11 forwarding when reattaching to terminal multiplexer sessions.

## Problem Solved

When using SSH agent forwarding:
1. SSH into a server: `SSH_AUTH_SOCK=/tmp/agent.1`
2. Start zellij: shells can access the agent
3. Detach and disconnect
4. SSH again: `SSH_AUTH_SOCK=/tmp/agent.2` (new socket!)
5. Reattach to zellij: old shells still point to `/tmp/agent.1` (broken)

**This feature fixes this by:**
- Capturing tracked environment variables when clients attach
- Applying them to all new panes
- Providing a `showenv` command for existing shells to update themselves

### Tracked Variables

- `DISPLAY`
- `SSH_ASKPASS`
- `SSH_AUTH_SOCK`
- `SSH_AGENT_PID`
- `SSH_CONNECTION`
- `WINDOWID`
- `XAUTHORITY`

## Usage

### Basic Usage

```bash
# Show all tracked variables
zellij showenv

# Show specific variable
zellij showenv SSH_AUTH_SOCK

# Shell-evaluable format
zellij showenv -s
```

### Output Formats

**Normal format:**
```
SSH_AUTH_SOCK=/tmp/ssh-XXX/agent.1234
-DISPLAY
```

**Shell format (`-s` flag):**
```bash
SSH_AUTH_SOCK="/tmp/ssh-XXX/agent.1234"; export SSH_AUTH_SOCK;
unset DISPLAY;
```

**Special characters:**

```bash
tmux showenv DISPLAY
DISPLAY=$\
tmux showenv -s DISPLAY
DISPLAY="\$\\"; export DISPLAY;
```

### Shell Integration

Add to `.zshrc` for zsh:
```bash
refresh_zellij_env() {
  if [ -n "$ZELLIJ" ]; then
    eval "$(zellij showenv -s 2>/dev/null)"
  fi
}
precmd_functions+=(refresh_zellij_env)
```

Add to `.bashrc` for bash:
```bash
refresh_zellij_env() {
  if [ -n "$ZELLIJ" ]; then
    eval "$(zellij showenv -s 2>/dev/null)"
  fi
}
PROMPT_COMMAND="refresh_zellij_env${PROMPT_COMMAND:+;$PROMPT_COMMAND}"
```

## Testing

### Build & Compile

```bash
cargo xtask build
```

### Unit Tests

Unit tests are in `zellij-server/src/lib.rs` and can be run with:

```bash
cargo test -p zellij-server --lib tests::

### Running E2E Tests

The e2e tests require Docker and a musl cross-compilation toolchain:

```bash
# Start Docker container
docker-compose up -d

# Build e2e binary (requires musl toolchain)
cargo xtask ci e2e --build

# Run the test
cargo xtask ci e2e --test environment_variables_are_updated_on_attach
```

### E2E Test Scenario

The test validates:

1. Start zellij
2. echo "SSH_AUTH_SOCK=$SSH_AUTH_SOCK" -> should be empty
3. Detach from zellij
4. Set `SSH_AUTH_SOCK=/tmp/test_agent_socket` in outer shell
5. Reattach to zellij session
6. echo "SSH_AUTH_SOCK=$SSH_AUTH_SOCK" -> should still be empty
7. Run `zellij showenv SSH_AUTH_SOCK` in the current pane -> should get the value from the outer shell: `SSH_AUTH_SOCK=/tmp/test_agent_socket`
8. Open new pane and echo "SSH_AUTH_SOCK=$SSH_AUTH_SOCK" -> should have `SSH_AUTH_SOCK=/tmp/test_agent_socket` in the newly spawned shell

The end snapshot should look like this:

On pane 1:

$ echo "SSH_AUTH_SOCK=$SSH_AUTH_SOCK"
SSH_AUTH_SOCK=
$ echo "SSH_AUTH_SOCK=$SSH_AUTH_SOCK"
SSH_AUTH_SOCK=
$ /usr/src/zellij/x86_64-unknown-linux-musl/release/zellij showenv SSH_AUTH_SOCK
SSH_AUTH_SOCK=/tmp/test_agent_socket
$

On pane 2:

$ echo "SSH_AUTH_SOCK=$SSH_AUTH_SOCK"
SSH_AUTH_SOCK=/tmp/test_agent_socket

This tests that for new shells, tracked variables are captured by zellij upon reattaching to the session and updated with their most recent value for new shells. Previously existing shells can't obviously be updated by zellij, hence we provide the showenv mechanism so that the user can update them easily.