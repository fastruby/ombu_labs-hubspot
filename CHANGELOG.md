main (unreleased)

- Update the development Gemfile.lock to Rails 8.1.4.1 and patched dependencies to clear all bundler-audit advisories
- Run the test suite on minitest >= 6.1 (Gemfile, Rails 8.0 and 8.1 gemfiles), adding minitest-mock since minitest 6 moved Minitest::Mock and #stub to that gem. Rails 7.x gemfiles stay on minitest 5
- Run Ruby 2.7 and 3.0 in CI against the Rails 7.0 and 7.1 gemfiles, since the lockfile now needs Ruby 3.2+
- Bump .ruby-version to 4.0.10
- Support HubSpot API Client 17.x to 20.x, which renamed the `basic_api#create` param to `simple_public_object_input_for_create`
- Raise the HubSpot API Client floor to 16.3, the first version with `crm.associations.v4` (older versions crashed in `save_lead_info`)

v0.2.1 / 2026-11-30 ([commits](https://github.com/fastruby/ombu_labs-hubspot/compare/v0.2.0...v0.2.1))

- Run the test suite in GitHub Actions on every PR, against Ruby 2.7 to 4.0 and Rails 7.0 to 8.1
- Test the lower bound of the HubSpot API Client range (14.x) in CI
- Fix the test suite on the committed Gemfile.lock by adding sprockets-rails for the dummy app
- Ignore built .gem files

v0.2.0 / 2026-01-27 ([commits](https://github.com/fastruby/ombu_labs-hubspot/compare/v0.1.1...v0.2.0))

- Adjust HubSpot API Client gem dependency to >= 14.0 < 17
- Updated gem dependency for HubSpot API Client to >= 14.0 < 17
- Updated documentation to reflect the new dependency range
- Added note about potential impacts of upgrading to version 17.0
- Adjusted services to ensure compatibility with HubSpot API Client versions 14.x, 15.x, and 16.x

v.0.1.1 / 2023-02-06  ([commits](https://github.com/fastruby/ombu_labs-hubspot/compare/v0.1.0...v0.1.1))

- Relax Rails version dependency to >= 6.0

v.0.1.0 / 2023-01-28 ([commits](https://github.com/fastruby/ombu_labs-hubspot/commits/v0.1.0/))

- Initial release
