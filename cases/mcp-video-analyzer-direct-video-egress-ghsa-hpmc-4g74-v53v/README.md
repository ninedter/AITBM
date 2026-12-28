# mcp-video-analyzer direct video fetch lacked destination filtering

**Date:** 2026-09-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** mcp-video-analyzer's direct adapter through 0.10.0, reachable from tools that accept client-supplied video URLs.

**Outside boundary:** The local test did not exercise a production service. The ability to retrieve meaningful data depends on target response format and deployment network reach. The extractBrowserFrames headless-Chrome page.goto sink and the Windows UNC path handling named in the maintainer notes are outside this direct-adapter boundary.

## Observation

The direct adapter used a video path extension as its selection check without enforcing destination address scope.

### Observed or reported sequence

1. I
2. n
3.  
4. t
5. h
6. e
7.  
8. r
9. e
10. p
11. o
12. r
13. t
14. e
15. d
16.  
17. t
18. e
19. s
20. t
21. ,
22.  
23. t
24. h
25. e
26.  
27. r
28. e
29. p
30. o
31. r
32. t
33. e
34. r
35.  
36. r
37. a
38. n
39.  
40. t
41. h
42. e
43.  
44. r
45. e
46. p
47. o
48. s
49. i
50. t
51. o
52. r
53. y
54. '
55. s
56.  
57. o
58. w
59. n
60.  
61. u
62. n
63. m
64. o
65. d
66. i
67. f
68. i
69. e
70. d
71.  
72. i
73. s
74. V
75. i
76. d
77. e
78. o
79. S
80. o
81. u
82. r
83. c
84. e
85. ,
86.  
87. d
88. e
89. t
90. e
91. c
92. t
93. P
94. l
95. a
96. t
97. f
98. o
99. r
100. m
101.  
102. a
103. n
104. d
105.  
106. d
107. o
108. w
109. n
110. l
111. o
112. a
113. d
114. D
115. i
116. r
117. e
118. c
119. t
120. V
121. i
122. d
123. e
124. o
125.  
126. f
127. u
128. n
129. c
130. t
131. i
132. o
133. n
134. s
135.  
136. d
137. i
138. r
139. e
140. c
141. t
142. l
143. y
144.  
145. a
146. g
147. a
148. i
149. n
150. s
151. t
152.  
153. a
154.  
155. l
156. o
157. c
158. a
159. l
160.  
161. l
162. o
163. o
164. p
165. b
166. a
167. c
168. k
169.  
170. s
171. e
172. r
173. v
174. e
175. r
176.  
177. a
178. t
179.  
180. h
181. t
182. t
183. p
184. :
185. /
186. /
187. 1
188. 2
189. 7
190. .
191. 0
192. .
193. 0
194. .
195. 1
196. :
197. 8
198. 9
199. 3
200. 1
201. /
202. x
203. .
204. m
205. p
206. 4
207. :
208.  
209. d
210. e
211. t
212. e
213. c
214. t
215. P
216. l
217. a
218. t
219. f
220. o
221. r
222. m
223.  
224. c
225. l
226. a
227. s
228. s
229. i
230. f
231. i
232. e
233. d
234.  
235. t
236. h
237. e
238.  
239. U
240. R
241. L
242.  
243. a
244. s
245.  
246. d
247. i
248. r
249. e
250. c
251. t
252.  
253. f
254. r
255. o
256. m
257.  
258. t
259. h
260. e
261.  
262. .
263. m
264. p
265. 4
266.  
267. p
268. a
269. t
270. h
271.  
272. a
273. l
274. o
275. n
276. e
277.  
278. a
279. n
280. d
281.  
282. d
283. o
284. w
285. n
286. l
287. o
288. a
289. d
290. D
291. i
292. r
293. e
294. c
295. t
296. V
297. i
298. d
299. e
300. o
301.  
302. f
303. e
304. t
305. c
306. h
307. e
308. d
309.  
310. i
311. t
312.  
313. a
314. n
315. d
316.  
317. w
318. r
319. o
320. t
321. e
322.  
323. t
324. h
325. e
326.  
327. r
328. e
329. s
330. p
331. o
332. n
333. s
334. e
335.  
336. t
337. o
338.  
339. d
340. i
341. s
342. k
343. .
344.  
345. N
346. o
347.  
348. M
349. C
350. P
351.  
352. t
353. o
354. o
355. l
356.  
357. w
358. a
359. s
360.  
361. i
362. n
363. v
364. o
365. k
366. e
367. d
368.  
369. i
370. n
371.  
372. t
373. h
374. a
375. t
376.  
377. t
378. e
379. s
380. t
381. ;
382.  
383. t
384. h
385. e
386.  
387. m
388. a
389. i
390. n
391. t
392. a
393. i
394. n
395. e
396. r
397.  
398. n
399. o
400. t
401. e
402. s
403.  
404. e
405. s
406. t
407. a
408. b
409. l
410. i
411. s
412. h
413.  
414. t
415. h
416. a
417. t
418.  
419. 8
420.  
421. M
422. C
423. P
424.  
425. t
426. o
427. o
428. l
429. s
430.  
431. a
432. n
433. d
434.  
435. t
436. h
437. e
438.  
439. C
440. L
441. I
442.  
443. r
444. o
445. u
446. t
447. e
448.  
449. U
450. R
451. L
452. s
453.  
454. t
455. h
456. r
457. o
458. u
459. g
460. h
461.  
462. t
463. h
464. e
465.  
466. s
467. a
468. m
469. e
470.  
471. c
472. h
473. e
474. c
475. k
476. ,
477.  
478. w
479. h
480. i
481. c
482. h
483.  
484. m
485. a
486. k
487. e
488. s
489.  
490. a
491.  
492. c
493. l
494. i
495. e
496. n
497. t
498. -
499. s
500. u
501. p
502. p
503. l
504. i
505. e
506. d
507.  
508. t
509. o
510. o
511. l
512.  
513. a
514. r
515. g
516. u
517. m
518. e
519. n
520. t
521.  
522. a
523.  
524. p
525. o
526. s
527. s
528. i
529. b
530. l
531. e
532.  
533. p
534. a
535. t
536. h
537. .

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

The case is in scope as a destination-control failure in the documented mcp-video-analyzer's direct adapter through 0.10.0, reachable from tools that accept client-supplied video URLs. Cn-1 is a candidate route. Deployment evidence and a complete scoring anchor remain UNKNOWN.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** No effective control. The adapter chose URLs by video file extension only and had no destination check; the maintainer says all tools shared this gap. [Source](https://github.com/guimatheus92/mcp-video-analyzer/security/advisories/GHSA-hpmc-4g74-v53v): GHSA-hpmc-4g74-v53v, PoC / Verification and Maintainer notes
- **Reach:** Anyone. The advisory says any MCP client or a prompt-injected agent can make the server fetch internal addresses through the URL argument. [Source](https://github.com/guimatheus92/mcp-video-analyzer/security/advisories/GHSA-hpmc-4g74-v53v): GHSA-hpmc-4g74-v53v, Impact section
- **Impact:** Data or action. In the reporter's test, the product's own functions fetched a loopback server's response and wrote it to disk. [Source](https://github.com/guimatheus92/mcp-video-analyzer/security/advisories/GHSA-hpmc-4g74-v53v): GHSA-hpmc-4g74-v53v, PoC / Verification and Maintainer notes
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [SSRF in the direct video adapter via no host/scheme/IP allowlist on client-supplied URLs](https://github.com/guimatheus92/mcp-video-analyzer/security/advisories/GHSA-hpmc-4g74-v53v)
- [VulnCheck CNA record CVE-2026-138033](https://www.cve.org/CVERecord?id=CVE-2026-138033)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
