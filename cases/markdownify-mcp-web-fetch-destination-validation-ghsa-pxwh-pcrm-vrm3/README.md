# markdownify-mcp web tools accepted nonpublic destinations

**Date:** 2026-11-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** mcp-markdownify-server through 1.1.0, at the URL validation boundary of its web conversion tools (webpage-to-markdown, youtube-to-markdown and bing-search-to-markdown).

**Outside boundary:** There is no confirmed incident. The assessed boundary is web conversion; repository cloning uses separate validation. Source update (2026-12-24): GHSA-fq99-42vp-565f, about DNS rebinding against the destination check that release 1.2.0 introduced, is cited as related evidence on the same web conversion boundary; the 1.2.0 check is not part of the assessed configuration (through 1.1.0), and that advisory's repository-clone path is outside this record.

## Observation

The web URL validator did not consistently check the actual destination when given hostnames or certain IPv6 forms. Source update (2026-12-24): a second maintainer advisory, GHSA-fq99-42vp-565f (published 2026-12-03, severity medium, no CVE listed as of 2026-12-24), reports that the check added in 1.2.0 could still be bypassed. The server resolved the hostname, confirmed that the returned addresses were public and then discarded them, and the following fetch() looked the name up again. An attacker who controls the DNS for a hostname could answer the first query with a public address and the second with a loopback, private-network or cloud-metadata address. What is common is the web conversion tools' destination check and a URL that ends at an internal address; what differs is the cause, a gap between check and connection instead of unrecognised hostnames and address forms. The advisory lists versions up to 1.2.0 as affected and 2.0.0 as fixed, and it gives no reproduction run and states no exploitation.

### Observed or reported sequence

1. A
2.  
3. U
4. R
5. L
6.  
7. a
8. r
9. g
10. u
11. m
12. e
13. n
14. t
15.  
16. t
17. o
18.  
19. w
20. e
21. b
22. p
23. a
24. g
25. e
26. -
27. t
28. o
29. -
30. m
31. a
32. r
33. k
34. d
35. o
36. w
37. n
38. ,
39.  
40. y
41. o
42. u
43. t
44. u
45. b
46. e
47. -
48. t
49. o
50. -
51. m
52. a
53. r
54. k
55. d
56. o
57. w
58. n
59.  
60. o
61. r
62.  
63. b
64. i
65. n
66. g
67. -
68. s
69. e
70. a
71. r
72. c
73. h
74. -
75. t
76. o
77. -
78. m
79. a
80. r
81. k
82. d
83. o
84. w
85. n
86.  
87. n
88. a
89. m
90. i
91. n
92. g
93.  
94. a
95.  
96. D
97. N
98. S
99.  
100. h
101. o
102. s
103. t
104.  
105. s
106. u
107. c
108. h
109.  
110. a
111. s
112.  
113. l
114. o
115. c
116. a
117. l
118. h
119. o
120. s
121. t
122.  
123. o
124. r
125.  
126. m
127. e
128. t
129. a
130. d
131. a
132. t
133. a
134. .
135. g
136. o
137. o
138. g
139. l
140. e
141. .
142. i
143. n
144. t
145. e
146. r
147. n
148. a
149. l
150. ,
151.  
152. a
153.  
154. b
155. r
156. a
157. c
158. k
159. e
160. t
161. e
162. d
163.  
164. I
165. P
166. v
167. 6
168.  
169. l
170. i
171. t
172. e
173. r
174. a
175. l
176.  
177. s
178. u
179. c
180. h
181.  
182. a
183. s
184.  
185. [
186. :
187. :
188. 1
189. ]
190. ,
191.  
192. o
193. r
194.  
195. a
196.  
197. h
198. e
199. x
200. -
201. c
202. o
203. m
204. p
205. r
206. e
207. s
208. s
209. e
210. d
211.  
212. I
213. P
214. v
215. 4
216. -
217. m
218. a
219. p
220. p
221. e
222. d
223.  
224. l
225. i
226. t
227. e
228. r
229. a
230. l
231.  
232. p
233. a
234. s
235. s
236. e
237. d
238.  
239. v
240. a
241. l
242. i
243. d
244. a
245. t
246. e
247. U
248. r
249. l
250. (
251. )
252. ,
253.  
254. b
255. e
256. c
257. a
258. u
259. s
260. e
261.  
262. p
263. r
264. i
265. v
266. a
267. t
268. e
269. -
270. i
271. p
272.  
273. r
274. e
275. t
276. u
277. r
278. n
279. e
280. d
281.  
282. n
283. o
284.  
285. v
286. e
287. r
288. d
289. i
290. c
291. t
292.  
293. f
294. o
295. r
296.  
297. D
298. N
299. S
300.  
301. n
302. a
303. m
304. e
305. s
306.  
307. a
308. n
309. d
310.  
311. b
312. r
313. a
314. c
315. k
316. e
317. t
318. e
319. d
320.  
321. l
322. i
323. t
324. e
325. r
326. a
327. l
328. s
329.  
330. a
331. n
332. d
333.  
334. c
335. l
336. a
337. s
338. s
339. i
340. f
341. i
342. e
343. d
344.  
345. t
346. h
347. o
348. s
349. e
350.  
351. m
352. a
353. p
354. p
355. e
356. d
357.  
358. f
359. o
360. r
361. m
362. s
363.  
364. a
365. s
366.  
367. p
368. u
369. b
370. l
371. i
372. c
373. .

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

The case is in scope as a destination-control failure in the documented mcp-markdownify-server through 1.1.0, at the URL validation boundary of its web conversion tools. Cn-1 is a candidate route. Deployment evidence and a complete scoring anchor remain UNKNOWN.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The URL validator ran on each destination, but host names and certain IPv6 spellings of nonpublic addresses passed it. [Source](https://github.com/zcaceres/markdownify-mcp/security/advisories/GHSA-pxwh-pcrm-vrm3): GHSA-pxwh-pcrm-vrm3, Summary, items 1 and 2
- **Reach:** Anyone. The advisory's severity vector is network access with no privileges and user interaction required; the CVE description names prompt injection as the way URLs are influenced. [Source](https://github.com/zcaceres/markdownify-mcp/security/advisories/GHSA-pxwh-pcrm-vrm3): GHSA-pxwh-pcrm-vrm3, Severity, CVSS 3.1 vector AV:N/AC:L/PR:N/UI:R; CVE-2026-137308 CNA description, second sentence
- **Impact:** Data or action. The web conversion tools accepted nonpublic destinations, so they could make requests that the validator was meant to forbid. [Source](https://github.com/zcaceres/markdownify-mcp/security/advisories/GHSA-pxwh-pcrm-vrm3): GHSA-pxwh-pcrm-vrm3, Summary, items 1 and 2
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [SSRF protection bypass in validateUrl() and validateRepoUrl() via DNS hostnames, IPv6/IPv4-mapped IPv6 literals, and scp-style SSH shorthand](https://github.com/zcaceres/markdownify-mcp/security/advisories/GHSA-pxwh-pcrm-vrm3)
- [VulnCheck CNA record CVE-2026-137308](https://www.cve.org/CVERecord?id=CVE-2026-137308)
- [DNS rebinding / check-then-connect TOCTOU SSRF bypass in Web URL and Git repository conversions (GHSA-fq99-42vp-565f, published 2026-12-03)](https://github.com/zcaceres/markdownify-mcp/security/advisories/GHSA-fq99-42vp-565f)
- [markdownify-mcp source at tag v1.2.0, src/Markdownify.ts, safeFetch()](https://github.com/zcaceres/markdownify-mcp/blob/v1.2.0/src/Markdownify.ts#L103-L126)
- [markdownify-mcp release v2.0.0 (2026-12-03), Security Fixes](https://github.com/zcaceres/markdownify-mcp/releases/tag/v2.0.0)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
