# Breaking changes: 5 -> main

Compared: `5` (65d7826) -> `main` (a1dad4f), generated 2026-12-07.

## Summary

The module now requires Silverstripe framework 6 and the `DeleteMembers` task was rewritten as a Symfony console command. The web form is gone, and members can only be deleted or anonymised from the command line.

## Breaking changes

### PHP

- `Sunnysideup\DeleteMembers\Tasks\DeleteMembers::run($request)` is removed and replaced by `execute(InputInterface $input, PolyOutput $output): int`. Code that calls `run()` or overrides it must be changed to use `execute()`.
- `DeleteMembers::getForm()` is removed, along with the browser form at `/dev/tasks/careful-delete-members`. Nothing in the browser can trigger the task any more. Use the CLI instead.
- Delete and anonymise now work only on the CLI (`Director::is_cli()`) and never on a live site. Web requests are refused with a failure exit code. Only `test` is still allowed outside the CLI. Previously, delete and anonymise worked through the web form on non-live sites.
- Input now comes from the CLI options `--type` / `-t` (required) and `--exclude` / `-e` (optional). The old positional arguments (`type exclude`) and POST fields no longer work. Update any scripts and cron jobs.
- The old `SecurityToken` check on web requests is removed.
- The config static `private static $segment` is replaced by `protected static string $commandName` with the same value, `careful-delete-members`. Any YAML or code that sets `segment` for this task no longer has an effect. Run the task with `sake tasks:careful-delete-members` (Silverstripe 6 command naming) instead of `dev/tasks/careful-delete-members`.
- `$title` is now typed `protected string`, and `$description` is now `protected static string`. Subclasses that redeclare them without these types will fail.
- Output now goes through `PolyOutput` instead of `DB::alteration_message()` and `echo`. Any output parsing may break.
- An invalid type now returns `Command::FAILURE` instead of triggering `user_error`.
- A new public method `getOptions(): array` is added. Subclasses that define their own `getOptions()` need to stay compatible with it.

### Composer

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.3.10`. Silverstripe 4 and 5 sites can no longer install this branch. Upgrade to Silverstripe 6 first.
