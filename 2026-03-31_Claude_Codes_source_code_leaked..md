---
subject: Claude Code's source code leaked.
from: Mark Kashef <Mark@earlyaidopterscommunity.com>
to: samin@aianswer.us
date: 2026-03-31T16:24:10.000Z
message_id: 9AT5QBZjQ2WTBKe4lEfgEA@geopod-ismtpd-77
gmail_id: 19d44bfff9e84c31
thread_id: 19d44bfff9e84c31
labels: CATEGORY_PROMOTIONS, UNREAD, INBOX
---

# Claude Code's source code leaked.

**From:** Mark Kashef <Mark@earlyaidopterscommunity.com>
**To:** samin@aianswer.us
**Date:** 2026-03-31T16:24:10.000Z

---

Hey there,

The entire Claude Code codebase accidentally shipped in a .map
file this morning.
2,000 files. All of it.

I went through every single one.

Found unreleased features buried in the code. UltraPlan. Silent
forks. Magic Docs. AI companions.

But first: Boris (the guy who built Claude Code) just dropped 15
tips that got over 1 million views in 24 hours.

I tested all 15. Here's what actually matters:

Teleport - Resume mobile sessions on desktop instantly
/loop - Autopilot mode. Check inbox every 30 minutes
automatically
Hooks - Auto-fire rules based on events (like your phone's
bedtime mode)
Work trees - Run 3 separate Claude sessions on different tasks
simultaneously
/batch - Spin up 15+ agents at once (token warning: expensive)

I'm showing you how to use each one. Live demos. Real workflows.

Plus I'm going deep on the leak in the Early AI-Dopters
community. How conversations actually work. Context management.
Security layers. The features coming soon.

Watch the breakdown here 
( https://t.dripemail2.com/c/eyJhbGciOiJIUzI1NiJ9.eyJhdWQiOiJkZXRvdXIiLCJpc3MiOiJtb25vbGl0aCIsInN1YiI6ImRldG91cl9saW5rIiwiaWF0IjoxNzc0OTc0OTI1LCJuYmYiOjE3NzQ5NzQ5MjUsImFjY291bnRfaWQiOiIyNTkwODg0IiwiZGVsaXZlcnlfaWQiOiJtMHIzcXI5MGtzdWVnN2JxaXZleCIsInRva2VuIjoibTByM3FyOTBrc3VlZzdicWl2ZXgiLCJzZW5kX2F0IjoxNzc0OTc0MjUwLCJlbWFpbF9pZCI6MTE2NTcwNjMsImVtYWlsYWJsZV90eXBlIjoiQnJvYWRjYXN0IiwiZW1haWxhYmxlX2lkIjo0Njc3Nzk5LCJ1cmwiOiJodHRwczovL3d3dy55b3V0dWJlLmNvbS93YXRjaD92PUpjWTFMZWtUOTU0Jl9fcz1pbjJ4dDExdjY5ZnpmeHBmNmh3NyJ9.tvSj5rTqdqrHAi7BOfaWYm51Nj3WL95jKWgyIzJDWkc )

Best,
Mark

P.S. Full leak analysis with GitHub link and PDF breakdown is in
the Early AI-Dopters community 
( https://t.dripemail2.com/c/eyJhbGciOiJIUzI1NiJ9.eyJhdWQiOiJkZXRvdXIiLCJpc3MiOiJtb25vbGl0aCIsInN1YiI6ImRldG91cl9saW5rIiwiaWF0IjoxNzc0OTc0OTI1LCJuYmYiOjE3NzQ5NzQ5MjUsImFjY291bnRfaWQiOiIyNTkwODg0IiwiZGVsaXZlcnlfaWQiOiJtMHIzcXI5MGtzdWVnN2JxaXZleCIsInRva2VuIjoibTByM3FyOTBrc3VlZzdicWl2ZXgiLCJzZW5kX2F0IjoxNzc0OTc0MjUwLCJlbWFpbF9pZCI6MTE2NTcwNjMsImVtYWlsYWJsZV90eXBlIjoiQnJvYWRjYXN0IiwiZW1haWxhYmxlX2lkIjo0Njc3Nzk5LCJ1cmwiOiJodHRwczovL3d3dy5za29vbC5jb20vZWFybHlhaWRvcHRlcnMvY2xhdWRlLWNvZGUtc291cmNlLWNvZGUtbGVhay13YWxrdGhyb3VnaC1oaWRkZW4tZmVhdHVyZXM_cD00NTYxMzhiMiZfX3M9aW4yeHQxMXY2OWZ6ZnhwZjZodzcifQ.FV17UqcOsXqg8BlpaD-0ZK2or072rriZCKF9NoVck9M )
. Unreleased features explained.

---------------------
To make sure you keep getting these emails, please add
Mark@earlyaidopterscommunity.com to your address book or allow list. Want out of
the loop? <a href="https://t.dripemail2.com/c/eyJhbGciOiJIUzI1NiJ9.eyJhdWQiOiJkZXRvdXIiLCJpc3MiOiJtb25vbGl0aCIsInN1YiI6ImRldG91cl9saW5rIiwiaWF0IjoxNzc0OTc0OTI1LCJuYmYiOjE3NzQ5NzQ5MjUsImFjY291bnRfaWQiOiIyNTkwODg0IiwiZGVsaXZlcnlfaWQiOiJtMHIzcXI5MGtzdWVnN2JxaXZleCIsInRva2VuIjoibTByM3FyOTBrc3VlZzdicWl2ZXgiLCJzZW5kX2F0IjoxNzc0OTc0MjUwLCJlbWFpbF9pZCI6MTE2NTcwNjMsImVtYWlsYWJsZV90eXBlIjoiQnJvYWRjYXN0IiwiZW1haWxhYmxlX2lkIjo0Njc3Nzk5LCJ1cmwiOiJodHRwczovL3d3dy5nZXRkcmlwLmNvbS9zdWJzY3JpYmVycy9pbjJ4dDExdjY5ZnpmeHBmNmh3Ny90b3BpY3M_ZD1tMHIzcXI5MGtzdWVnN2JxaXZleCZleGNsdWRlX2NsaWNrPTEmX19zPWluMnh0MTF2NjlmemZ4cGY2aHc3In0.0DHg75lWQN_NaW_dqjo8FVeUpE0_jHwy0hhZFdn2_WY">Unsubscribe</a>.

Our postal address: 511 Lacolle Way, Ottawa, ON K4A 5B6

Hey there,

The entire Claude Code codebase accidentally shipped in a .map file this
morning.

2,000 files. All of it.

I went through every single one.

Found unreleased features buried in the code. UltraPlan. Silent forks. Magic
Docs. AI companions.

But first: Boris (the guy who built Claude Code) just dropped 15 tips that got
over 1 million views in 24 hours.

I tested all 15. Here's what actually matters:

Teleport - Resume mobile sessions on desktop instantly
/loop - Autopilot mode. Check inbox every 30 minutes automatically
Hooks - Auto-fire rules based on events (like your phone's bedtime mode)
Work trees - Run 3 separate Claude sessions on different tasks simultaneously
/batch - Spin up 15+ agents at once (token warning: expensive)

I'm showing you how to use each one. Live demos. Real workflows.

Plus I'm going deep on the leak in the Early AI-Dopters community. How
conversations actually work. Context management. Security layers. The features
coming soon.

Watch the breakdown here
[https://t.dripemail2.com/c/eyJhbGciOiJIUzI1NiJ9.eyJhdWQiOiJkZXRvdXIiLCJpc3MiOiJtb25vbGl0aCIsInN1YiI6ImRldG91cl9saW5rIiwiaWF0IjoxNzc0OTc0OTI1LCJuYmYiOjE3NzQ5NzQ5MjUsImFjY291bnRfaWQiOiIyNTkwODg0IiwiZGVsaXZlcnlfaWQiOiJtMHIzcXI5MGtzdWVnN2JxaXZleCIsInRva2VuIjoibTByM3FyOTBrc3VlZzdicWl2ZXgiLCJzZW5kX2F0IjoxNzc0OTc0MjUwLCJlbWFpbF9pZCI6MTE2NTcwNjMsImVtYWlsYWJsZV90eXBlIjoiQnJvYWRjYXN0IiwiZW1haWxhYmxlX2lkIjo0Njc3Nzk5LCJ1cmwiOiJodHRwczovL3d3dy55b3V0dWJlLmNvbS93YXRjaD92PUpjWTFMZWtUOTU0Jl9fcz1pbjJ4dDExdjY5ZnpmeHBmNmh3NyZ1dG1fc291cmNlPWRyaXAmdXRtX21lZGl1bT1lbWFpbCZ1dG1fY2FtcGFpZ249Q2xhdWRlK0NvZGUlMjdzK3NvdXJjZStjb2RlK2xlYWtlZC4ifQ.kiA7FVI1In_lvGiN24mJtbpwD8j_6_4F1OyptFgrYz4]

Best,
Mark

P.S. Full leak analysis with GitHub link and PDF breakdown is in the Early
AI-Dopters community
[https://t.dripemail2.com/c/eyJhbGciOiJIUzI1NiJ9.eyJhdWQiOiJkZXRvdXIiLCJpc3MiOiJtb25vbGl0aCIsInN1YiI6ImRldG91cl9saW5rIiwiaWF0IjoxNzc0OTc0OTI1LCJuYmYiOjE3NzQ5NzQ5MjUsImFjY291bnRfaWQiOiIyNTkwODg0IiwiZGVsaXZlcnlfaWQiOiJtMHIzcXI5MGtzdWVnN2JxaXZleCIsInRva2VuIjoibTByM3FyOTBrc3VlZzdicWl2ZXgiLCJzZW5kX2F0IjoxNzc0OTc0MjUwLCJlbWFpbF9pZCI6MTE2NTcwNjMsImVtYWlsYWJsZV90eXBlIjoiQnJvYWRjYXN0IiwiZW1haWxhYmxlX2lkIjo0Njc3Nzk5LCJ1cmwiOiJodHRwczovL3d3dy5za29vbC5jb20vZWFybHlhaWRvcHRlcnMvY2xhdWRlLWNvZGUtc291cmNlLWNvZGUtbGVhay13YWxrdGhyb3VnaC1oaWRkZW4tZmVhdHVyZXM_cD00NTYxMzhiMiZfX3M9aW4yeHQxMXY2OWZ6ZnhwZjZodzcmdXRtX3NvdXJjZT1kcmlwJnV0bV9tZWRpdW09ZW1haWwmdXRtX2NhbXBhaWduPUNsYXVkZStDb2RlJTI3cytzb3VyY2UrY29kZStsZWFrZWQuIn0.9QCeh2AXB_cmjt9BfgT9jntmDOp5FWmI4tLh2b_PSM8].
Unreleased features explained.

To make sure you keep getting these emails, please add
Mark@earlyaidopterscommunity.com to your address book or allow list. Want out of
the loop? Unsubscribe
[https://t.dripemail2.com/c/eyJhbGciOiJIUzI1NiJ9.eyJhdWQiOiJkZXRvdXIiLCJpc3MiOiJtb25vbGl0aCIsInN1YiI6ImRldG91cl9saW5rIiwiaWF0IjoxNzc0OTc0OTI1LCJuYmYiOjE3NzQ5NzQ5MjUsImFjY291bnRfaWQiOiIyNTkwODg0IiwiZGVsaXZlcnlfaWQiOiJtMHIzcXI5MGtzdWVnN2JxaXZleCIsInRva2VuIjoibTByM3FyOTBrc3VlZzdicWl2ZXgiLCJzZW5kX2F0IjoxNzc0OTc0MjUwLCJlbWFpbF9pZCI6MTE2NTcwNjMsImVtYWlsYWJsZV90eXBlIjoiQnJvYWRjYXN0IiwiZW1haWxhYmxlX2lkIjo0Njc3Nzk5LCJ1cmwiOiJodHRwczovL3d3dy5nZXRkcmlwLmNvbS9zdWJzY3JpYmVycy9pbjJ4dDExdjY5ZnpmeHBmNmh3Ny90b3BpY3M_ZD1tMHIzcXI5MGtzdWVnN2JxaXZleCZleGNsdWRlX2NsaWNrPTEmX19zPWluMnh0MTF2NjlmemZ4cGY2aHc3JnV0bV9zb3VyY2U9ZHJpcCZ1dG1fbWVkaXVtPWVtYWlsJnV0bV9jYW1wYWlnbj1DbGF1ZGUrQ29kZSUyN3Mrc291cmNlK2NvZGUrbGVha2VkLiJ9.BWB33VB-6_6APE3asNV1rfN8ZCv3YNt-M_oPSk1BOGQ].

Our postal address: 511 Lacolle Way, Ottawa, ON K4A 5B6

Click Me
[https://t.dripemail2.com/c/eyJhbGciOiJIUzI1NiJ9.eyJhdWQiOiJkZXRvdXIiLCJpc3MiOiJtb25vbGl0aCIsInN1YiI6ImRldG91cl9saW5rIiwiaWF0IjoxNzc0OTc0OTI1LCJuYmYiOjE3NzQ5NzQ5MjUsImFjY291bnRfaWQiOiIyNTkwODg0IiwiZGVsaXZlcnlfaWQiOiJtMHIzcXI5MGtzdWVnN2JxaXZleCIsInRva2VuIjoibTByM3FyOTBrc3VlZzdicWl2ZXgiLCJzZW5kX2F0IjoxNzc0OTc0MjUwLCJlbWFpbF9pZCI6MTE2NTcwNjMsImVtYWlsYWJsZV90eXBlIjoiQnJvYWRjYXN0IiwiZW1haWxhYmxlX2lkIjo0Njc3Nzk5LCJ1cmwiOiJodHRwczovL2dldGRyaXAuY29tP2V4Y2x1ZGVfY2xpY2s9MSZoX2NsaWNrPTEifQ.lcW2o9_HNb2VkodfXx9rzutvX1I4Dwf17HmNylVvY9g][https://u54493632.ct.sendgrid.net/wf/open?upn=u001.NIEJUwd-2FCS-2Be8tawYIunePCH-2FXdomqWdbKbtZgM7aB3pSOa5eZyvu-2Fy0YP6Vr8nzZg4X8by3wBro6OKQg5Kboo7aA4UclWi-2FB6keSkLY6GlBxYAXPkxLaWatveh0BrNKzfIDQNsArr926VqDboXFJXJFIBin0tcF1LIDQ8WUCUOqsC4bmxohapP0rVdqEN6zdndjav15VJ8vqeW5rBousnNGqom66T6ygOjVcZsgP-2BAFa06p2zsklkZLKUfQdejjLWTv2kLD2QrDCwTgCHaxU45-2BFJi0D1PBnNB4I-2B02SA60ROUlcKty2g45E-2BlfDfu0la7MAG2MWI-2BkI9wF7kYA83lWQgAV-2FTloytQhTFle4nfQ-2Fm-2BSrsUtm12dXcaQqVCW2pkt8lTZ5TWiubWv6itHTUUBD-2BtbW3Y5thSUtIgEipHZC1AZB3zRhM4kkWXH7Ad1qegZISAnfLNOqZpLvxz-2B6vT-2ByBp-2F1v74D7lqVX1Q714L2AL4iD43fabmzR98-2FIh0aJ5Pai88I38YYA5Hu6aSAqpcvYNh1k7UhLUOgr1dOqKcKo7TJbwqA6h07WdMcOjaAw1dvIQQRzHcijmEYsXMkjaz1yLSUme-2BDeiBswJX8FOJ8S-2BS4yjkrn58zIXjuBXgYBGywhFitUQBVpVnR8fx13C6MRIlBgU-2FbVCgwq5K-2BLuoWCLvpSbQ88rvi28qpaQVNhE2RoWl7KLjdfrooinT1RClS0LuVKYQK8BNb5-2Flr6BIHXqutB5RPr1fRmYJpQm-2BSGuaN-2FDeW0XGq3O3QCqSFN904SrnbqKhHeoQoAB7UkzvC-2F-2FdMV6y4ALaQzW-2BcHEypoSBAv6UGtaFlWCjOFtMiQ-3D-3D]
