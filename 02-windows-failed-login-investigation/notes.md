# Investigation Notes

## Purpose
Keep a concise, privacy-safe record of the Windows authentication log review.

## Filters used
- Log: **Windows Logs → Security**
- First filter: Event ID `4625`
- Second filter: Event ID `4624`

## Observations
- One Event ID 4625 entry was visible in the filtered view.
- No repeated 4625 entries were observed in that view.
- The failed event showed Logon Type 2 (Interactive).
- The failed event showed Status `0xC000006D` and SubStatus `0xC0000380`.
- The General tab displayed the failure text: “An error occurred during Logon.”
- XML values recorded: LogonProcessName `User32`, ProcessName `C:\Windows\System32\svchost.exe`, AuthenticationPackageName `Negotiate`.
- A nearby Event ID 4624 entry was observed five seconds earlier and showed Logon Type 5 (Service).

## Interpretation limits
- The two events have different logon types. Do not assume they refer to the same account or session.
- A single failed logon does not establish brute force or malicious intent.
- The source address and account identifiers were redacted and are intentionally not stored here.
- The exact meaning of the substatus should be verified before assigning a cause.

## Next steps
- Add sanitized screenshots captured from the author's own machine.
- Optionally review a wider time window for corroborating events.
- Verify code meanings with authoritative Microsoft documentation.
