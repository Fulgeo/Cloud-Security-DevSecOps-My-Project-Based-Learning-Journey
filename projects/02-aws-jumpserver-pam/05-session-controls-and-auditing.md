# 05 — Sessions, Audits, Command Controls and Access Revocation

[← Identities and access](04-identities-assets-and-access.md) | [Next: native SSH and credentials →](06-native-ssh-and-credential-lifecycle.md)

## Step 1 — Generate and inspect audit evidence

I opened the Linux target from the engineer's web terminal, then opened the administrator's Audits area. Asset sessions identified the human user, target, account, protocol, start time and duration.

![Engineer asset session history showing managed account and target](evidence/engineer-asset-sessions.png)

The Session commands page was useful because it showed commands and their recorded output while a session was still active, including harmless `date` and `echo` tests.

![Recorded commands and responses](evidence/session-command-output.png)

KoKo logs later confirmed creation of a replay file, command recorder initialization and replay upload at session end. I did not independently verify historical replay playback end to end.

For a SOC investigation, target SSH logs alone may show a shared account and PAM source IP. The corresponding PAM login/session/command records can establish which platform identity initiated the session. Timestamp/time-zone normalization is important because the target showed UTC and the PAM UI used Jakarta time.

## Step 2 — Experiment with command restriction

I created a command group, `Lab-Restricted-Commands`, with a harmless test command (`whoami`), then associated it with a command-filter policy for the applicable user/asset/account. The rule action was Reject; the case-insensitive option controls matching case, not Linux shell behavior. I enabled clipboard paste for the controlled test.

Observed single-command test:
```text
pam-admin@ip-10-10-2-20:~$ whoami
Command `whoami` is forbidden
```

However, I pasted several lines at once and saw:
```text
hostname
whoami
WHOAMI
id
ip-10-10-2-20
pam-admin
WHOAMI: command not found
uid=1002(pam-admin) gid=1002(pam-admin) groups=1002(pam-admin),100(users)
```

JumpServer's command listing grouped the paste under the first command and recorded subsequent content as its reply. The single-command rule worked, but this multi-line test demonstrated that interactive command filtering is not a reliable OS privilege boundary. I left the parser behavior as an open limitation; I did not attempt to bypass controls on a real system.

The accept case was understood without redundant tests. Production controls should rely on target-side privileges, carefully designed policies and audit evidence rather than filtering shell strings alone.

## Step 3 — Monitor and control online sessions

From the administrator's Online sessions view, I explored:
- **Monitor:** see the current terminal activity in real time.
- **Pause:** temporarily stop the engineer from interacting with the terminal.
- **Terminate:** end the brokered session.

These operations were tested in the lab. Session logs and command output remained visible through the audits interface.

## Step 4 — Revoke authorization and retest

I disabled/revoked the engineer's applicable asset permission and returned to the engineer's workspace. The authorized asset list showed no data / total 0.

![Engineer asset list after authorization revocation](evidence/access-revoked.png)

This verifies that the engineer no longer had an asset to initiate a new authorized connection through that policy. It does not establish that every existing session was automatically terminated by policy revocation; use the terminate action when needed and validate active sessions separately. I restored access for later native SSH testing.

## Step 5 — Check OS privilege separately

A first attempt to inspect sudo permissions from the restricted account asked for a password. The target password was locked, so I switched to an authorized SSM administrative session:

```bash
sudo passwd -S pam-admin
sudo -l -U pam-admin
```

The account was not allowed to run sudo. Just Enough Administration means granting only the needed commands/rights at the managed host. Central automation can distribute OS-side policy, but that was outside this basic PAM lab.

**Result:** I demonstrated session attribution, command recording, online monitoring, pause, termination, new-access revocation and the separate target-side privilege boundary. The multi-line parser limitation is explicitly retained.
