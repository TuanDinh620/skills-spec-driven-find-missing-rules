## ADDED Requirements

### Requirement: Independent configuration approval
A vision rider configuration MUST be reviewed and approved by a second configuration analyst, never by the analyst who built it.

Source: Product owner's answer 1.

#### Scenario: A second analyst approves the configuration
- **GIVEN** one configuration analyst built the rider configuration
- **WHEN** a second configuration analyst reviews and approves it
- **THEN** the configuration has been reviewed and approved by a different analyst

#### Scenario: The builder attempts to approve the configuration
- **GIVEN** a configuration analyst built the rider configuration
- **WHEN** that same analyst attempts to review and approve it
- **THEN** the configuration is not approved by that analyst

### Requirement: Dependent eligibility
A vision rider MUST cover dependents when the group covers dependents on its medical plan, subject to the same age limit as that plan.

Source: Product owner's answer 2.

#### Scenario: The group covers dependents on its medical plan
- **GIVEN** the group covers dependents on its medical plan
- **WHEN** dependent eligibility for the vision rider is determined
- **THEN** the rider covers dependents subject to the medical plan's age limit

#### Scenario: The group does not cover dependents on its medical plan
- **GIVEN** the group does not cover dependents on its medical plan
- **WHEN** dependent eligibility for the vision rider is determined
- **THEN** the rider does not cover dependents

#### Scenario: A dependent exceeds the medical plan's age limit
- **GIVEN** a dependent exceeds the age limit on the group's medical plan
- **WHEN** dependent eligibility for the vision rider is determined
- **THEN** that dependent is not covered by the rider

### Requirement: New-hire waiting period
A vision rider for a new hire in a waiting period MUST start when that new hire's medical coverage starts.

Source: Product owner's answer 3.

#### Scenario: Medical coverage starts
- **GIVEN** a new hire is in a waiting period
- **WHEN** the new hire's medical coverage starts
- **THEN** the rider starts when the medical coverage starts

#### Scenario: Medical coverage has not started
- **GIVEN** a new hire is in a waiting period and medical coverage has not started
- **WHEN** the rider start is determined
- **THEN** the rider starts when the medical coverage starts

### Requirement: Go-live readiness
A vision rider MUST NOT go live until Fabrikam Vision Services accepts a synthetic test eligibility file and the eight standard test claims pay as expected.

Source: Product owner's answer 5.

#### Scenario: Eligibility file and claims tests pass
- **GIVEN** Fabrikam Vision Services accepts a synthetic test eligibility file and the eight standard test claims pay as expected
- **WHEN** go-live readiness is assessed
- **THEN** both stated go-live conditions are met

#### Scenario: An eligibility file or claims test fails
- **GIVEN** Fabrikam Vision Services has not accepted the synthetic test eligibility file or one or more of the eight standard test claims do not pay as expected
- **WHEN** go-live readiness is assessed
- **THEN** the rider does not go live

### Requirement: Cancellation before go-live
If a group's coverage ends before go-live, the rider request MUST be cancelled and Fabrikam Vision Services MUST be told to drop the group.

Source: Product owner's answer 6.

#### Scenario: Group coverage ends before go-live
- **GIVEN** a group's coverage ends before the rider goes live
- **WHEN** the request is handled
- **THEN** the request is cancelled and Fabrikam Vision Services is told to drop the group

### Requirement: Mid-year allowances and frequency limits
For a vision rider that starts mid-year, its allowances and frequency limits MUST start fresh on the rider's effective date and MUST NOT be prorated.

Source: Product owner's answer 7.

#### Scenario: Rider starts mid-year
- **GIVEN** a vision rider starts mid-year
- **WHEN** its allowances and frequency limits take effect
- **THEN** they start fresh on the rider's effective date and are not prorated

### Requirement: Setup lead time
A vision rider MUST take effect on the first day of a month at least 30 calendar
days after its configuration is approved, unless the product owner and
underwriting approve an exception.

#### Scenario: Short-notice start needs approval
- **GIVEN** a configuration approved on 2025-06-10
- **WHEN** the group asks to start on 2025-07-01
- **THEN** the setup is held until the product owner and underwriting approve the exception