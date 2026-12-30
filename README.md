# Payment Reliability Programme: Reducing UPI Failures

A **simulated** project management plan using Excel, Miro and Jira. It follows on from my [Payment Failure Analysis](https://github.com/chinmay-pawar1318/Payment-Failure-Dashboard) project. All data, dates, roles and progress are made up.

## The problem
In the sample data, **24.7% of UPI payments through Bank C failed**, against 6.3% to 10.8% at other banks. Bank timeouts caused 31 of the 38 failures.

## Goal and scope
| Item | Plan |
|---|---|
| Goal | Bring the Bank C UPI failure rate below 12% |
| Duration | 6 weeks, from 4 January 2027 |
| In scope | Timeout analysis, bank escalation, retry prompt, testing, rollout |
| Out of scope | Card and NetBanking failures, Bank C's internal systems |
| Success measure | Weekly UPI failure rate for Bank C |

The 12% target is a first step, close to the highest rate among the other banks.

## Proposed payment flow
![Proposed payment flow](payment_flow.png)

A timeout does not prove that a payment failed. The flow checks the status first:
- **Success:** show success.
- **Failed:** offer a retry or another method.
- **Pending:** wait, and do not retry, to avoid a double debit.

## Sprint plan
| Sprint | Focus | Work |
|---|---|---|
| 1 | Investigate and design | Analyse timeouts, raise with Bank C, map the flow, design the failure screen |
| 2 | Build the fix | Safe retry, other payment method, status check, failure tracking |
| 3 | Test and launch | Test cases, pilot on 10% of traffic, rollout and review |

![Jira board, simulated Sprint 1](jira_board.png)

## Schedule
![Six-week Gantt chart](gantt.png)

## Roles
The RACI chart shows who is Responsible, Accountable, Consulted and Informed for each activity, so every activity has a clear owner.

## Top risks
| Risk | Level | Response |
|---|---|---|
| Bank C is slow to respond | High | Agree an escalation contact and response time early |
| Build takes longer than planned | High | Review progress weekly and cut low-priority items |
| Retry causes a double debit | Medium (severe impact) | Check the first payment status before any retry |

## Status reporting
The workbook includes an example week 3 report with overall status, progress, blockers and the decision needed.

## What I would measure after launch
- Bank C UPI failure rate, weekly
- Customers who complete payment after a failure
- Drop-off on the failure screen
- Double debit complaints

## Files
- `Payment Reliability Programme.xlsx`: charter, RACI, Gantt, risks, status report
- `jira_export.csv`: task list exported from Jira
- `payment_flow.pdf`: flow diagram from Miro
