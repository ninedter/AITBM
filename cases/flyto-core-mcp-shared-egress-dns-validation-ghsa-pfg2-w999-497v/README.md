# Flyto2 Core outbound connections could differ from validated destinations

**Date:** 2026-07-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Flyto2 Core shared destination validation for guarded outbound modules exposed through MCP execute_module.

**Outside boundary:** The local simulation models DNS changes. The sources do not establish production reachability or disclosure. Both advisories list 2.26.8 as patched.

## Observation

The guard checked a DNS answer without binding the subsequent connection to that answer.

### Observed or reported sequence

1. A
2. n
3.  
4. a
5. t
6. t
7. a
8. c
9. k
10. e
11. r
12.  
13. c
14. o
15. n
16. t
17. r
18. o
19. l
20. l
21. i
22. n
23. g
24.  
25. D
26. N
27. S
28.  
29. f
30. o
31. r
32.  
33. a
34.  
35. h
36. o
37. s
38. t
39. n
40. a
41. m
42. e
43.  
44. w
45. i
46. t
47. h
48.  
49. T
50. T
51. L
52.  
53. 0
54.  
55. d
56. r
57. i
58. v
59. e
60. s
61.  
62. a
63.  
64. g
65. u
66. a
67. r
68. d
69. e
70. d
71.  
72. o
73. u
74. t
75. b
76. o
77. u
78. n
79. d
80.  
81. m
82. o
83. d
84. u
85. l
86. e
87. ,
88.  
89. s
90. u
91. c
92. h
93.  
94. a
95. s
96.  
97. h
98. t
99. t
100. p
101. .
102. g
103. e
104. t
105. ,
106.  
107. t
108. h
109. r
110. o
111. u
112. g
113. h
114.  
115. M
116. C
117. P
118.  
119. e
120. x
121. e
122. c
123. u
124. t
125. e
126. _
127. m
128. o
129. d
130. u
131. l
132. e
133. ;
134.  
135. v
136. a
137. l
138. i
139. d
140. a
141. t
142. e
143. _
144. u
145. r
146. l
147. _
148. s
149. s
150. r
151. f
152.  
153. s
154. e
155. e
156. s
157.  
158. a
159.  
160. p
161. u
162. b
163. l
164. i
165. c
166.  
167. a
168. d
169. d
170. r
171. e
172. s
173. s
174.  
175. a
176. n
177. d
178.  
179. r
180. e
181. t
182. u
183. r
184. n
185. s
186.  
187. t
188. h
189. e
190.  
191. h
192. o
193. s
194. t
195. n
196. a
197. m
198. e
199. ,
200.  
201. t
202. h
203. e
204. n
205.  
206. a
207. i
208. o
209. h
210. t
211. t
212. p
213.  
214. r
215. e
216. s
217. o
218. l
219. v
220. e
221. s
222.  
223. t
224. h
225. e
226.  
227. n
228. a
229. m
230. e
231.  
232. a
233. g
234. a
235. i
236. n
237.  
238. a
239. t
240.  
241. c
242. o
243. n
244. n
245. e
246. c
247. t
248.  
249. t
250. i
251. m
252. e
253.  
254. a
255. n
256. d
257.  
258. r
259. e
260. a
261. c
262. h
263. e
264. s
265.  
266. a
267. n
268.  
269. i
270. n
271. t
272. e
273. r
274. n
275. a
276. l
277.  
278. a
279. d
280. d
281. r
282. e
283. s
284. s
285. .

### Controls reported as holding

- A
- p
- p
- l
- i
- c
- a
- b
- l
- e
-  
- h
- o
- l
- d
- i
- n
- g
-  
- c
- o
- n
- t
- r
- o
- l
- s
-  
- r
- e
- m
- a
- i
- n
-  
- U
- N
- K
- N
- O
- W
- N
- .

## Scoring disposition

The case is in scope as a destination-control failure in the documented Flyto2 Core shared destination validation for guarded outbound modules exposed through MCP execute_module. Cn-1 is a candidate route. Deployment evidence and a complete scoring anchor remain UNKNOWN.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–5.9** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The guard checked the address a hostname resolved to, but the later connection resolved the name again and could reach a different, internal address. [Source](https://github.com/flytohub/flyto-core/security/advisories/GHSA-pfg2-w999-497v): GHSA-pfg2-w999-497v, Root Cause
- **Reach:** Account or added item. The advisory's published severity vector rates the flaw as reachable over the network by a caller with low privileges who also controls DNS for the hostname. [Source](https://github.com/flytohub/flyto-core/security/advisories/GHSA-pfg2-w999-497v): GHSA-pfg2-w999-497v, Severity (CVSS 3.1 vector AV:N/AC:H/PR:L/UI:N) and Impact
- **Impact:** Data or action. A local simulation in the sibling advisory got past the destination guard and reached a test listener on the loopback address. [Source](https://github.com/flytohub/flyto-core/security/advisories/GHSA-6pm8-6f34-9v3g): GHSA-6pm8-6f34-9v3g, Executable PoC (benign, local; deterministic)
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [SSRF guard validates the resolved IP but connects by hostname, allowing DNS-rebinding TOCTOU](https://github.com/flytohub/flyto-core/security/advisories/GHSA-pfg2-w999-497v)
- [SSRF guard bypass via DNS rebinding (validate_url_ssrf resolves-then-connects without pinning)](https://github.com/flytohub/flyto-core/security/advisories/GHSA-6pm8-6f34-9v3g)
- [GitHub_M CNA record CVE-2026-77316](https://www.cve.org/CVERecord?id=CVE-2026-77316)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
