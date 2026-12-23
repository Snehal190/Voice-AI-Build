# One-pager: IndiGo rebooking voice agent

**Snehal Bandi · 23 December 2026 · Agent ID** `d9b4c67b-2e7c-4b3c-a2c6-223fda9fe6f0`

## Problem
When a flight is cancelled, every passenger needs a new plan at once and contact centre queues grow. IndiGo cancelled 1,232 flights in November 2025 [1]. In December 2025, its cancellations affected 9.82 lakh passengers [2].

## Solution
Riya calls the passenger, verifies PNR and last name, explains the cancellation, offers flights with free seats, then rebooks one or raises a full refund. She acts only after a clear yes. This fits the DGCA rule that the passenger is offered an alternate flight or a refund [3].

## Cost per call
| | AI agent | Human agent |
|---|---|---|
| Rate per minute | ₹5.5 (Bolna shows $0.06) | ₹25 to ₹30 [4] |
| Average call | ₹17 (measured: $0.19 over 4 calls, 2m 52s average) | ₹79 (estimate: same length at ₹27.5) |

$1 is taken as ₹92, from Bolna's own price list.

## Business case (estimate)
| Step | Number |
|---|---|
| Cancelled flights in a month | 1,232 [1] |
| Passengers per flight | about 165 (3.8 lakh a day ÷ 2,300 flights [5]) |
| Bookings to call, at 2 passengers each (assumption) | about 1 lakh |
| All human: 1 lakh × ₹79 | ₹79 lakh |
| AI calls everyone, humans take 30% (assumption) | ₹17 lakh + ₹24 lakh = ₹41 lakh |
| **Monthly saving** | **about ₹38 lakh** |

## Latency
| | Median | Worst |
|---|---|---|
| Phone, first sound after the caller finishes | 0.7 s | 1.6 s |
| Phone, full answer after a tool call | 4.8 s | 4.9 s |

From Bolna's logs of the 12:36 call: 14 replies and 3 tool calls. Times start when Bolna finishes hearing the caller, so the pause used to detect the end of speech (set to 0.5 to 0.8 s) comes on top. During tool calls a waiting line plays in under 0.7 s, so the passenger does not hear silence. The tools themselves answer in about 0.3 s. Most of the wait is the waiting line finishing first.

## Risks and guardrails
1. **Acts without consent:** a clear yes is required, and vague answers are asked again.
2. **Leaks booking data:** no flight details before verification, and two attempts only.
3. **Invents facts:** flights, seats and amounts come only from the tools.

## Test status
Phone: the 12:36 call verified the booking, offered flights, rebooked 6E 453 seat 14C with 3 of 3 tools succeeding, and hung up by itself. It used an earlier prompt version.
Round 1: 12 of 20 chat cases passed. Failures were fixed or are listed as open in `test_log.md`.

## Pilot
4 weeks on one route. Go if at least 60% of calls finish without a human and there are zero actions without a clear yes. Otherwise, no-go.

## Sources
1. asianews.network, "IndiGo disruptions: Airline cancelled 1,232 flights in November"
2. ETV Bharat / PTI, 4 February 2026, DGCA data for December 2025
3. DGCA CAR Section 3, Series M, Part IV, via vikaspedia.in
4. edesy.in, "AI vs Human Call Center" (2026). A vendor blog, so treat as indicative
5. patrika.com, 2025
