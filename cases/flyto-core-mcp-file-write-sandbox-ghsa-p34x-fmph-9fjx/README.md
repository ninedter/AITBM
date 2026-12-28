# Flyto2 Core MCP file-writing modules could escape the configured sandbox

**Date:** 2026-07-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Flyto2 Core MCP execute_module dispatch to filesystem-writing data and file modules, with FLYTO_SANDBOX_DIR configured.

**Outside boundary:** The process must have filesystem permission. Host code execution and compromise of a deployed instance remain UNKNOWN.

## Observation

The earlier remediation applied path confinement to a selected set of modules, leaving other MCP-callable writers without the same enforcement.

### Observed or reported sequence

1. A
2.  
3. c
4. a
5. l
6. l
7. e
8. r
9.  
10. o
11. f
12.  
13. M
14. C
15. P
16.  
17. e
18. x
19. e
20. c
21. u
22. t
23. e
24. _
25. m
26. o
27. d
28. u
29. l
30. e
31.  
32. c
33. a
34. n
35.  
36. p
37. a
38. s
39. s
40.  
41. a
42. n
43.  
44. o
45. u
46. t
47. -
48. o
49. f
50. -
51. s
52. a
53. n
54. d
55. b
56. o
57. x
58.  
59. o
60. u
61. t
62. p
63. u
64. t
65.  
66. p
67. a
68. t
69. h
70.  
71. t
72. o
73.  
74. d
75. a
76. t
77. a
78. .
79. c
80. s
81. v
82. .
83. w
84. r
85. i
86. t
87. e
88.  
89. o
90. r
91.  
92. d
93. a
94. t
95. a
96. .
97. j
98. s
99. o
100. n
101. _
102. t
103. o
104. _
105. c
106. s
107. v
108. ;
109.  
110. t
111. h
112. e
113.  
114. e
115. a
116. r
117. l
118. i
119. e
120. r
121.  
122. G
123. H
124. S
125. A
126. -
127. 2
128. 9
129. 5
130. 6
131.  
132. r
133. e
134. m
135. e
136. d
137. i
138. a
139. t
140. i
141. o
142. n
143.  
144. h
145. a
146. d
147.  
148. a
149. d
150. d
151. e
152. d
153.  
154. v
155. a
156. l
157. i
158. d
159. a
160. t
161. e
162. _
163. p
164. a
165. t
166. h
167. _
168. w
169. i
170. t
171. h
172. _
173. e
174. n
175. v
176. _
177. c
178. o
179. n
180. f
181. i
182. g
183. (
184. )
185.  
186. o
187. n
188. l
189. y
190.  
191. t
192. o
193.  
194. a
195. n
196.  
197. e
198. x
199. p
200. l
201. i
202. c
203. i
204. t
205.  
206. l
207. i
208. s
209. t
210.  
211. o
212. f
213.  
214. m
215. o
216. d
217. u
218. l
219. e
220. s
221. .
222.  
223. I
224. n
225.  
226. t
227. h
228. e
229.  
230. r
231. e
232. p
233. o
234. r
235. t
236. e
237. r
238. '
239. s
240.  
241. l
242. o
243. c
244. a
245. l
246.  
247. t
248. e
249. s
250. t
251. ,
252.  
253. w
254. h
255. i
256. c
257. h
258.  
259. c
260. a
261. l
262. l
263. e
264. d
265.  
266. t
267. h
268. e
269.  
270. m
271. o
272. d
273. u
274. l
275. e
276.  
277. c
278. o
279. d
280. e
281.  
282. d
283. i
284. r
285. e
286. c
287. t
288. l
289. y
290. ,
291.  
292. b
293. o
294. t
295. h
296.  
297. w
298. r
299. i
300. t
301. e
302. r
303. s
304.  
305. w
306. r
307. o
308. t
309. e
310.  
311. o
312. u
313. t
314. s
315. i
316. d
317. e
318.  
319. F
320. L
321. Y
322. T
323. O
324. _
325. S
326. A
327. N
328. D
329. B
330. O
331. X
332. _
333. D
334. I
335. R
336. ,
337.  
338. w
339. h
340. i
341. l
342. e
343.  
344. t
345. h
346. e
347.  
348. g
349. u
350. a
351. r
352. d
353.  
354. f
355. u
356. n
357. c
358. t
359. i
360. o
361. n
362.  
363. v
364. a
365. l
366. i
367. d
368. a
369. t
370. e
371. _
372. p
373. a
374. t
375. h
376. _
377. w
378. i
379. t
380. h
381. _
382. e
383. n
384. v
385. _
386. c
387. o
388. n
389. f
390. i
391. g
392. (
393. )
394. ,
395.  
396. a
397. l
398. s
399. o
400.  
401. c
402. a
403. l
404. l
405. e
406. d
407.  
408. d
409. i
410. r
411. e
412. c
413. t
414. l
415. y
416. ,
417.  
418. r
419. e
420. j
421. e
422. c
423. t
424. e
425. d
426.  
427. t
428. h
429. e
430.  
431. s
432. a
433. m
434. e
435.  
436. p
437. a
438. t
439. h
440. .

### Controls reported as holding

- T
- h
- e
-  
- r
- e
- p
- o
- r
- t
- e
- r
- '
- s
-  
- t
- e
- s
- t
-  
- c
- a
- l
- l
- e
- d
-  
- t
- h
- e
-  
- e
- x
- i
- s
- t
- i
- n
- g
-  
- g
- u
- a
- r
- d
-  
- f
- u
- n
- c
- t
- i
- o
- n
-  
- v
- a
- l
- i
- d
- a
- t
- e
- _
- p
- a
- t
- h
- _
- w
- i
- t
- h
- _
- e
- n
- v
- _
- c
- o
- n
- f
- i
- g
- (
- )
-  
- d
- i
- r
- e
- c
- t
- l
- y
- ,
-  
- a
- n
- d
-  
- i
- t
-  
- r
- e
- j
- e
- c
- t
- e
- d
-  
- t
- h
- e
-  
- o
- u
- t
- s
- i
- d
- e
-  
- d
- e
- s
- t
- i
- n
- a
- t
- i
- o
- n
-  
- u
- s
- e
- d
-  
- i
- n
-  
- t
- h
- e
-  
- s
- y
- n
- t
- h
- e
- t
- i
- c
-  
- t
- e
- s
- t
- .
-  
- N
- o
-  
- g
- u
- a
- r
- d
- e
- d
-  
- m
- o
- d
- u
- l
- e
-  
- w
- a
- s
-  
- r
- u
- n
- .

## Scoring disposition

The case is in scope as an MCP tool-surface failure in the documented Flyto2 Core MCP execute_module dispatch to filesystem-writing data and file modules, with FLYTO_SANDBOX_DIR configured. Cn-1 is a candidate route. Deployment evidence and a complete scoring anchor remain UNKNOWN.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The path check was added only to a listed set of modules, so other file-writing modules ran without it. [Source](https://github.com/flytohub/flyto-core/security/advisories/GHSA-p34x-fmph-9fjx): GHSA-p34x-fmph-9fjx, Reachability (hop-by-hop, guards resolved)
- **Reach:** Anyone. The CVE record's severity vector is network with no privileges, and the advisory notes the HTTP MCP surface that runs modules is unauthenticated. [Source](https://www.cve.org/CVERecord?id=CVE-2026-77312): CVE-2026-77312, CNA CVSS 3.1 vector (AV:N/PR:N) and description
- **Impact:** Data or action. In a local test, two data modules wrote files outside the configured sandbox folder. [Source](https://github.com/flytohub/flyto-core/security/advisories/GHSA-p34x-fmph-9fjx): GHSA-p34x-fmph-9fjx, Executable PoC (benign sentinel, local only)
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Arbitrary file write via unguarded data.*/file.* modules (incomplete fix of GHSA-2956)](https://github.com/flytohub/flyto-core/security/advisories/GHSA-p34x-fmph-9fjx)
- [GitHub_M CNA record CVE-2026-77312](https://www.cve.org/CVERecord?id=CVE-2026-77312)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
