# Initial Ubuntu26 CIS V1.0.0 August 2026

## CIS Benchmark 1.0.0

## December 2026 - QA fixes

- audit binary syver v0.24.0, checksums verified against the RSA signature
- fetch audit output: copy mode collects the audit files, failures warn
- audit_only: host stops after the audit, under any tag selection
- check mode: audit runs skipped, audit_only stops the host
- audit summary and compliance facts read the post audit results
- 1.1.1.11: discovery script covers every kernel, mounted, loaded and loadable modules
- 1.1.2.1.x: masked tmp.mount not taken as managing /tmp (addresses https://github.com/ansible-lockdown/UBUNTU26-CIS/issues/11) - Thank you @Doriangaensslen
- handlers: restarts skip stopped services (addresses https://github.com/ansible-lockdown/UBUNTU26-CIS/issues/12) - Thank you @Doriangaensslen
- 5.4.1.1 - 5.4.1.3: stricter login.defs values kept
- 5.4.1.5: stricter INACTIVE value kept
- pre-commit: ansible-lint v26.11.1
- audit binary syver v0.22.0
- previous audit content no longer removed before copy or extract
- ci: PR pipelines triggered by pull_request, not pull_request_target; fork and Dependabot PRs skipped
- ci: first-interaction welcome job removed
- ci: PR pipelines merged into lockdown_workflow.yml
- ci: each run publishes its result as a pipeline badge
- ci: test instance destroyed unless debug is enabled
- ci: Dependabot update target set to the 1.0.0 benchmark line
- ci: actions/checkout v7.0.1, aws-actions/configure-aws-credentials v6.3.2
- ci: add-to-project action pinned to v2.0.1
- README: pipeline badges read the published results
- check mode: package gates on auditd, aide, apparmor, sudo, pwquality, cron, time sync, rsyslog and ufw
- mount options: fstab source, fstype, options, dump and passno kept
- /tmp remount: only a busy mount tolerated, tmp.mount reload errors surface
- auditd immutable check moved to prelim, auditctl -s enabled 2
- auditd rules: auid>=UID_MIN
- UID_MIN discovered from /etc/login.defs by default, first match only, before the pre-remediation audit
- unused min_int_gid removed
- pre-remediation audit import tagged run_audit
- discovery: shadow, rsyslog config, chage and passwd errors no longer hidden
- handlers: syslog restart check-mode gate on the rsyslog package
- lockdown_audit.yml.j2: min_int_uid and ubtu26cis_dotfile_exclusions passed to the audit
- 1.1.1.x: module unload tolerates in-use and builtin modules, in-use flags a reboot only when the module config changed
- 1.1.1.x, 3.1.2, 3.2.x: install lines use /bin/false
- 1.1.1.7: single-item when inline
- 1.1.1.11: discovery script not run in check mode before it is written, warning only on findings
- 1.1.2.1.2-4: options applied to tmpfs /tmp in fstab
- 1.3.1.2: only apparmor=0 removed, grub.d files included
- 1.3.1.2: apparmor.service enabled and started
- 1.4.1: grub user file mode 0700
- 1.5.7: apport defaults written only while apport is installed
- 1.6.1, 1.6.2, 1.6.3: motd, issue and issue.net owned by root
- 1.6.6: skipped when /etc/motd is absent
- 1.7.6: Enable=true commented in the lowercase xdmcp block only
- 1.7.6: xdmcp tag corrected
- 1.7.7: WaylandEnable inserted after anchored daemon section
- 2.1.6, 2.1.15: automated tag typo
- 2.1.15: snmp tag
- 2.4.2.1: daemon group discovery errors no longer hidden
- 3.1.1: grub cmdline check anchored, run only for the grub method
- 3.1.2: wireless driver discovery skips interfaces with no driver module
- 3.1.2: wireless driver config change flags a reboot
- 3.2.7: unload of listed modules tolerates in-use modules
- 5.2.3: comments removed from the task file
- 5.2.4: every NOPASSWD tag on a line converted in one run
- 5.3.3.1.3: root_unlock_time under 60 commented out in faillock.conf
- 5.3.3.3.1: remember set in pwhistory.conf, removed from the pam_pwhistory profile line
- 5.3.3.3.2: enforce_for_root added to the pam_pwhistory profile line
- 5.3.3.3.3: use_authtok added to the pam_pwhistory profile line
- 5.3.3.4.1: nullok removed from pam_unix lines only
- 5.4.1.x: chage, useradd and passwd failures no longer hidden
- 5.4.2.1, 5.4.2.2: warn only, no account locked or deleted
- 5.4.2.3: tagged audit, awk only
- 5.4.3.1: nologin lines commented out in /etc/shells
- 5.4.3.3: 50-umask.sh leaves a stricter umask in place
- 6.1.2.1: package facts recaptured after the rsyslog install
- 6.1.2.4: skipped when rsyslog is not installed
- 6.2.1.1: package facts recaptured after the auditd install
- 6.2.1.3, 6.2.1.4: audit=1 and audit_backlog_limit set in GRUB_CMDLINE_LINUX, removed from GRUB_CMDLINE_LINUX_DEFAULT
- 6.2.1.3, 6.2.1.4: GRUB_CMDLINE_LINUX created when absent
- 6.2.3.36: warning when augenrules --check reports drift
- 6.2.4.1, 6.2.4.3: hidden audit log files included
- 6.2.4.3: log files group adm, log_group = adm
- 6.2.4.4: log directory mode g-w,o-rwx, skipped when absent
- 7.1.x: file state checks are list tests, hard links accepted
- 7.1.11: files removed mid-run tolerated
- 7.1.12: benchmark fstype and mount exclusions, files and directories only
- 7.2.1: pwconv run when accounts are not shadowed
- 7.2.3: group check without pwck
- 7.2.8: duplicate group names read from /etc/group
- 7.2.9: users selected by valid shell; homes created and fixed in the interactive UID range, others warned
- 7.2.9: unused discovered_interactive_regular_users removed
- 7.2.9, 7.2.10: shared and / homes warned, not changed
- 7.2.10: dot file mode, owner and group per benchmark; .forward and .rhosts warned
- 7.2.10: each dot file handled once, nested homes no longer flip ownership
- 7.2.10: root dot files fixed with ubtu26cis_dotdir_include_root
- 7.2.11: interactive UID range and root only, empty home list handled
- 7.2.11: owner and group from the passwd discovery line
- 1.1.1.x: fs_with_cves.sh reports loaded modules, exact module name match

## November 2026 - QA fixes

- audit binary syver v0.20.0
- audit file renamed syver.yml, goss_template tag renamed syver_template
- optional syver release signature check with gpgv, off by default (audit_bin_verify_signature)
- audit_system_type passed to run_audit.sh (-w for Workstation)
- audit summary reports "not run in check mode" under --check
- previous audit content removed before copy or extract
- /tmp management auto discovered (ubtu26cis_tmp_svc: auto), bridged to the audit
- bridge passes disruption_high, sudoers exclude list, system_users_shell, playbook_user and sugroup
- workflow actions pinned to release tags, actions.lock and dependabot added
- README rendered from the canonical template
- automated and manual tags set from the 1.0.0 benchmark
- playbook user password check matches the exact account name
- 5.2.4 prelim password and lock checks skip users in ubtu26cis_sudoers_exclude_nopasswd_list
- 1.7.7 WaylandEnable=false only applied when an X11 session exists (addresses https://github.com/ansible-lockdown/UBUNTU26-CIS/issues/2) - Thank you @sam-stenvall-iceye
- 2.1.21 keeps xserver-common when ubtu26cis_desktop_required is true (addresses https://github.com/ansible-lockdown/UBUNTU26-CIS/issues/3) - Thank you @sam-stenvall-iceye
- 2.1.19 removes nginx-plus with nginx
- 3.1.2 wireless adapter discovery gated on found devices
- 3.2.7 module discovery runs under bash (addresses https://github.com/ansible-lockdown/UBUNTU26-CIS/issues/4) - Thank you @Doriangaensslen
- handlers flushed under any tag selection, before the post remediation audit (addresses https://github.com/ansible-lockdown/UBUNTU26-CIS/issues/4) - Thank you @Doriangaensslen
- README: select a level with --tags, not --skip-tags level2
- 3.3.1.14, 3.3.1.15, 3.3.2.5, 3.3.2.6 applied on routers; 3.3.2.3, 3.3.2.4 skipped on routers
- 5.2.2 removes Defaults !use_pty
- 5.2.6 timestamp_timeout discovery ignores comments, replace matches any value
- pam-auth-update handlers flushed after 5.3.x
- 5.4.1.x connecting user identified by ubtu26cis_playbook_user
- 5.4.1.6 never expires the connecting user's password
- 5.4.2.2 GID 0 account names matched exactly
- 5.4.2.7 sets nologin on system accounts with a valid shell; playbook user and ubtu26cis_system_users_shell excluded
- 5.4.2.8 locks accounts set to nologin in the same run
- 5.4.2.x and 7.2.x interactive users exclude /usr/bin/false and any nologin path, whole account names matched
- 5.4.2.8 and 7.2.2 lock accounts without creating a home directory
- 5.4.3.3 only umask values weaker than 027 changed, /etc/bash.bashrc included
- 6.1.2.4 rsyslog config lookup returns a single path
- 6.1.3.1 symlinked log files followed, README mode per benchmark
- 7.2.9 ACLs skip home directories that do not exist
- set -o pipefail on every shell task
- auditd stop/start handlers skipped in containers; immutable auditd rule change flags a reboot
- update-grub handler failures no longer hidden
- fs_with_cves.sh template header
- 5.4.2.6 umask set in /root/.profile and /root/.bashrc, weak values replaced, .bash_profile no longer written
- 5.4.2.2 removed accounts dropped from the captured user list
- 5.2.4 NOPASSWD exclusion matches whole names, indented lines and an empty list
- 5.3.3.1.x faillock arguments removed from /usr/share/pam-configs at any position in one run
- 7.2.9 home directories created for interactive users only
- 7.2.10, 7.2.11 dot file owner matched on the exact home directory
- 7.2.11 dot directories in root's home included (ubtu26cis_dotdir_include_root)
- auditd rules reloaded whenever they are not immutable
- 7.1.11 world writable files and directories found per mount and changed with the file module
- 7.1.13 SGID removed with SUID
- 5.4.3.3 weak umask lines in /etc/profile.d commented out
- 5.4.1.5 existing users with a password hash, root unless ubtu26cis_uses_root
- 5.4.1.1, 5.4.1.2 playbook user matched by whole name
- 1.5.10 hard core lines above 0 commented out
- 1.4.1 bootloader password task no_log
- 2.3.3.2 chrony restarted when the user line changes
- 7.1.5 - 7.1.8 shadow and gshadow files group shadow
- 1.6.1 warning for motd.d files with system information
- 6.1.3.1 ubtu26cis_logfile_perms_exclude
- 3.2.7 site module deny list ubtu26cis_net_modules_unneeded (60-cis-network-disabled.conf)
- 5.4.2.5 root path warning for empty and current directory entries
- 5.4.2.5 permissions applied regardless of ubtu26cis_uses_root
- 7.2.5 - 7.2.7 unused pwck -r pipe removed
- 5.2.3 log file touch idempotent

## November 2026 - 1.0.0 public

- workflow updates
- pre-commit update

## October 2026 - QA fixes

- audit binary switched from goss to syver v0.15.1
- prelim_goss_available renamed prelim_audit_bin_available
- README audit section describes syver
- 7.2.9 and 7.2.10 home directory discovery runs when either control is enabled
- 7.2.7 and 7.2.8 duplicate name warnings use the registered variable
- task level tags aligned to Profile Applicability, 33 tasks
- 1.1.2.1.1 to 1.1.2.7.1 missing partition warnings now fire
- 1.1.2.3.1 /home warning checks the /home mount
- 5.2.5 sudoers discovery gated on 5.2.5 only, rule_5.2.6 tag removed
- 5.3.2.1 to 5.3.2.4 pam discovery tasks run in check mode
- 5.3.3.2.1 to 5.3.3.2.7 pwquality config discovery gated and tagged
- 6.2.4.5 to 6.2.4.7 audit file discovery tagged
- 6.2.4.1 sets the mode on each audit log file, not the log directory
- 6.2.4.4 keeps owner access on the audit log directory
- 1.3.1.3 and 1.3.1.4 apparmor profile glob now expands, failures reported
- 5.3.3.1.1 to 5.3.3.1.3 faillock regexps fixed
- 5.4.1.6 current date computed in a shell
- 7.2.2 empty password accounts looped individually
- 5.4.2.2 GID 0 members looped individually
- 7.2.8 checks group names
- 3.2.3 blacklists dccp
- 2.1.6 vsftpd package name corrected
- 2.1.16 masks inetutils-inetd.service
- 5.2.6 timestamp_timeout regexp fixed
- 5.2.2 sudoers edit validated with visudo
- 6.1.2.6 imtcp regexps escape the parentheses
- 2.1.3 removes or masks the kea DHCP server packages and units
- 3.1.2 wireless discovery runs in a shell so the glob expands
- 5.3.3.4.4 adds use_authtok when pam_unix lacks it
- 6.1.3.1 lastlog, wtmp and btmp get their own mode
- 1.2.1.3 sets owner and mode on non-conforming gpg key files
- 1.6.10 uses ubtu26cis_sshd_banner_file
- 2.2.1 nis client gated on ubtu26cis_nis_client_required
- 2.2.4 and 2.2.6 remove every listed client package
- 5.2.1 installs sudo-rs by default
- 5.4.3.1 removes nologin lines from /etc/shells
- 6.1.1.1.4 checks the /etc/tmpfiles.d override, vendor file left alone
- 6.1.1.1.5 journald rotation defaults set to the benchmark example values
- 1.5.11 and 1.5.12 coredump settings written to a coredump.conf.d drop-in under [Coredump]
- 1.2.1.6 and 1.2.1.9 set owner and mode per file and report changes
- 2.1.22 exim4 changes run update-exim4.conf
- 2.3.3.3 unmasks chrony before starting it
- 2.4.2.1 runs only when at is installed, group daemon when present
- 3.2.1 to 3.2.6 unload the module
- 5.4.3.2 sets TMOUT with typeset -xr
- 6.1.2.4 finds the rsyslog config in /etc/rsyslog.conf and rsyslog.d only
- 7.1.11 sticky bit step skips when no directories are found
- route flush handlers use sysctl -w and no longer write /etc/sysctl.conf
- auditd user exclusions exclude the listed users, not everyone else
- ubtu26_ptrace_value renamed ubtu26cis_ptrace_value
- tasks that change files named PATCH in 1.1.1.11, 5.4.2.5, 5.4.3.2 and 7.2.10
- bridge passes ubtu26cis_tmp_svc to the audit
- 6.1.2.2 unmasks and starts rsyslog
- 6.1.2.4 auth logging goes to /var/log/auth.log
- 6.2.3.18 and 6.2.3.25 rules include fchmodat2 and renameat2
- 6.2.3.32 and 6.2.3.33 rules cover b32 and use auid!=unset
- 6.2.3.x watch rules use -a always,exit -F path= and -F dir= instead of the deprecated -w
- 6.2.3.4 clock_settime rule filters a0=0x0, localtime rule keyed localtime-change
- 6.2.3.8 watches /etc/network/interfaces, interfaces.d and /etc/netplan
- 6.2.3.27 to 6.2.3.31 rules set arch=b64 and auid!=unset
- 6.2.3.34 -c written to 01-initialize.rules
- auditd rule files written 0640 so 6.2.4.5 does not change them on the next run
- 6.2.3.8 and 6.2.3.9 directory rules written only when the directory exists
- 6.3.2 cron service task no longer reports changed every run
- 6.3.2 defaults to dailyaidecheck.timer, the benchmark method
- README example audit summary, links and defaults comments corrected
- 6.3.2 timer path keeps the packaged dailyaidecheck.service and no longer starts a scan each run
- 6.3.3 and audit_bins no longer list autrace
- 7.1.11 world-writable file fix no longer updates file timestamps
- AIDE timer OnCalendar order fixed
- warn_control_id set on the warning task, not the block
- WARN and WARNING task kinds renamed AUDIT
- duplicate system_is_container default removed
- unused ubtu26cis_ipv4_required and legacy_boot bridge entry removed
- molecule scenarios run the role via roles:, read-only role_name var removed
- 1.1.1.11, 3.2.7 and 6.2.3.36 named AUDIT, scored tag removed
- ufw IPT_SYSCTL and log_martians tasks no longer tagged always
- ufw outbound allow tasks tagged rule_4.1.4
- pam-configs templates no longer start with the managed-by header
- /tmp systemd handler enables and unmasks tmp.mount
- /tmp mount busy warning now fires
- auditd handlers tolerate a skipped immutable check or augenrules check
- duplicate Grub update handler removed
- unused iptables handlers removed
- octal and absolute file modes made relative
- register placed after changed_when and failed_when
- 3.1.2 wireless discovery register renamed to discovered_wireless_adapters
- ansible_env and ansible_local replaced with ansible_facts
- meta platform version set to resolute
- Company name updated to MindPoint Group - A Quantum Sky Company
- unused ubtu26cis_skip_for_test removed
- bridge template rule section end marker added
- bridge passes ubtu26cis_dconf_db_name through to the audit
- bridge passes ubtu26cis_warning_banner through to the audit
- 5.1.13 and 5.1.14 KexAlgorithms include mlkem768x25519-sha256 and sntrup761x25519-sha512
- 5.1.5 to 5.1.24 sshd settings written to /etc/ssh/sshd_config.d/00-cis-sshd.conf so other drop-ins cannot override them
- sshd_config keeps its Include line, CIS keywords placed above it are commented out
- bridge passes ubtu26cis_sshd_cis_conf to the audit
- 6.2.3.21 toggle moved into numeric order
- remove schedules from workflows

## September 2026

- 2.2.1, 2.3.2.2, 2.3.3.3: added the missing patch tag, --tags patch skipped them
- 5.4.1.2, 6.1.1.1.1/4/5, 6.1.2.4/5/7 and the journald conf.d helper: added patch beside audit
- 5.1.5: goss vars now emit nothing when the sshd access list is empty
- 5.3.2.1: pam_unix.j2 renamed to unix.j2 to match the src the task resolves
- auditd exception template: prefixed allow_auditd_uid_user_exclusions
- remount_tmp: /tmp mount-busy tasks flattened, each carries listen
- unix.j2: kept the newline after the Password stanza, it was joining Password-Initial
- defaults split into defaults/main/main.yml and defaults/main/audit.yml
- vars/audit.yml moved to defaults/main/audit.yml, audit toggles moved in with it
- audit settings now overridable from inventory, group_vars, host_vars and molecule
- prelim include_vars of audit.yml removed, defaults/main/ auto-loads
- molecule sets audit_content and audit_conf_source in converge vars
- CONTRIBUTING.md replaced with the canonical org-wide copy. It now states that pull
  requests come from approved contributors, how to be onboarded through the Discord
  server, and that issues remain open to everyone
- README gained a Contributing section under Community pointing at CONTRIBUTING.md
- Emoji removed from README headings
- 2.2.1 "Ensure NIS Client is not installed" -> "Ensure nis client is not installed"
- 5.4.2.5 "Ensure root PATH Integrity" -> "Ensure root path integrity"
- 6.2.3.32 and 6.2.3.33 restored the benchmark's quoting around the syscall names
  ("init_module", "finit_module", "delete_module"); the task names are single-quoted
  YAML scalars so the inner double quotes are literal
- separator spacing normalised to " | " in 4 task names (5.1.5, 5.1.6, 5.4.1.5,
  6.2.4.1/2/3/4) - a missing space made the title parsers read the suffix as part of
  the control title
- 6.2.3.x auditd: the privileged command exclude rendered `(asdfmnop|)` when
  `ubtu26cis_priv_command_excluded_mounts` is empty (the default), an empty alternative
  that GNU grep matches against every line, so `grep -Ev` discarded every mount and no
  privileged commands were found. The alternation is now gated on a non-empty list
- 6.2.3.x auditd: the task registered `discovered_privileged_commands` but
  `templates/audit/99_auditd.rules.j2` reads `discovered_privilege_processes` behind an
  `is defined` guard, so no `-k privileged` rules were ever written. Register renamed
- 7.1.13 used `find ... -perm \( -02000 or -04000 \)`; find takes `\(` as the mode
  argument and `or` is not a find operator, so with `failed_when: false` the SUID/SGID
  review reported clean on every host. Now `\( -perm -02000 -o -perm -04000 \)`
- 3.2.1-3.2.6 modprobe tasks looped two lines against one fixed regexp, so the second
  item replaced what the first wrote and only the blacklist line survived. Each item now
  carries its own regexp, and the regexps moved to double quotes - in a single-quoted
  YAML scalar `\\s` stays literal and can never match
- 3.1.2 wrote `install <mod> true` with a regexp naming "true" rather than the module;
  now `/bin/true` and the module name

## Alignment to CIS Ubuntu Linux 26.04 LTS Benchmark v1.0.0 - August 2026

Full control alignment against v1.0.0 (350 controls). All rule IDs, task names and
toggles now match the benchmark exactly.
