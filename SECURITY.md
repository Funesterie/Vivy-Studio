# Security notes

The default listener is loopback-only. Do not deploy the demo to a public interface without HTTPS and a nontrivial access token. Keep `.env`, session storage and database credentials outside version control. The local signing key persists in the data directory; it is generated independently per installation. Remove access to backups before sharing an installation. No real API key is needed for tests. Report security issues privately to the maintainers; never post credentials or personal data in a public issue.
