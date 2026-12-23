# Shipping service

## Update 2026-11-24 17:04
QA verified on Chrome, Firefox and Safari. Moving to Done.

## Update 2026-11-29 08:39
Root cause looks like a race condition between the cart and inventory services.

## Update 2026-12-04 06:25
Added a regression test, see the linked PR.

## Update 2026-12-09 09:05
Blocked on the payments provider sandbox, they have an outage.

## Update 2026-12-16 13:04
Confirmed fixed in production after the 14:00 deploy.

## Update 2026-12-23 07:41
Could we split this into two tickets? The API part and the UI part are independent.
