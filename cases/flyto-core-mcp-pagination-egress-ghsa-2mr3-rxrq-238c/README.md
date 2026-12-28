# Flyto2 Core pagination followed unvalidated destinations

**Date:** 2026-07-11

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Flyto2 Core http.paginate invoked through MCP execute_module, including response-driven pagination; structured advisory range through 2.26.7 (report text: through 2.26.6), patched in 2.26.8.

**Outside boundary:** The source does not establish network access in deployed systems. The report labels versions through 2.26.6; the structured advisory lists through 2.26.7 and names 2.26.8 as patched.

## Observation

The module applied its destination policy to the initial request and omitted it from subsequent pagination requests.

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
12. '
13. s
14.  
15. f
16. i
17. r
18. s
19. t
20. -
21. p
22. a
23. g
24. e
25.  
26. r
27. e
28. s
29. p
30. o
31. n
32. s
33. e
34.  
35. c
36. a
37. n
38.  
39. p
40. o
41. i
42. n
43. t
44.  
45. a
46.  
47. L
48. i
49. n
50. k
51.  
52. r
53. e
54. l
55. =
56. "
57. n
58. e
59. x
60. t
61. "
62.  
63. h
64. e
65. a
66. d
67. e
68. r
69.  
70. a
71. t
72.  
73. a
74. n
75.  
76. i
77. n
78. t
79. e
80. r
81. n
82. a
83. l
84.  
85. a
86. d
87. d
88. r
89. e
90. s
91. s
92. ;
93.  
94. h
95. t
96. t
97. p
98. .
99. p
100. a
101. g
102. i
103. n
104. a
105. t
106. e
107.  
108. v
109. a
110. l
111. i
112. d
113. a
114. t
115. e
116. d
117.  
118. o
119. n
120. l
121. y
122.  
123. t
124. h
125. e
126.  
127. i
128. n
129. i
130. t
131. i
132. a
133. l
134.  
135. b
136. a
137. s
138. e
139. _
140. u
141. r
142. l
143.  
144. a
145. n
146. d
147.  
148. f
149. o
150. l
151. l
152. o
153. w
154. e
155. d
156.  
157. t
158. h
159. a
160. t
161.  
162. U
163. R
164. L
165.  
166. w
167. i
168. t
169. h
170. o
171. u
172. t
173.  
174. r
175. e
176. v
177. a
178. l
179. i
180. d
181. a
182. t
183. i
184. o
185. n
186. ,
187.  
188. a
189. g
190. g
191. r
192. e
193. g
194. a
195. t
196. i
197. n
198. g
199.  
200. t
201. h
202. e
203.  
204. i
205. n
206. t
207. e
208. r
209. n
210. a
211. l
212.  
213. b
214. o
215. d
216. y
217.  
218. i
219. n
220. t
221. o
222.  
223. t
224. h
225. e
226.  
227. r
228. e
229. t
230. u
231. r
232. n
233. e
234. d
235.  
236. i
237. t
238. e
239. m
240. s
241. .
242.  
243. T
244. h
245. e
246.  
247. a
248. d
249. v
250. i
251. s
252. o
253. r
254. y
255. '
256. s
257.  
258. s
259. u
260. m
261. m
262. a
263. r
264. y
265.  
266. a
267. l
268. s
269. o
270.  
271. n
272. a
273. m
274. e
275. s
276.  
277. c
278. u
279. r
280. s
281. o
282. r
283.  
284. a
285. n
286. d
287.  
288. o
289. f
290. f
291. s
292. e
293. t
294.  
295. U
296. R
297. L
298. s
299. ,
300.  
301. b
302. u
303. t
304.  
305. t
306. h
307. e
308.  
309. f
310. i
311. x
312.  
313. c
314. o
315. m
316. m
317. i
318. t
319.  
320. s
321. t
322. a
323. t
324. e
325. s
326.  
327. t
328. h
329. a
330. t
331.  
332. o
333. f
334. f
335. s
336. e
337. t
338. ,
339.  
340. p
341. a
342. g
343. e
344.  
345. a
346. n
347. d
348.  
349. c
350. u
351. r
352. s
353. o
354. r
355.  
356. s
357. t
358. r
359. a
360. t
361. e
362. g
363. i
364. e
365. s
366.  
367. s
368. t
369. a
370. y
371.  
372. o
373. n
374.  
375. t
376. h
377. e
378.  
379. a
380. l
381. r
382. e
383. a
384. d
385. y
386. -
387. v
388. a
389. l
390. i
391. d
392. a
393. t
394. e
395. d
396.  
397. b
398. a
399. s
400. e
401.  
402. h
403. o
404. s
405. t
406. .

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

The case is in scope as a destination-control failure in the documented Flyto2 Core http.paginate invoked through MCP execute_module, including response-driven pagination. Cn-1 is a candidate route. Deployment evidence and a complete scoring anchor remain UNKNOWN.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The module checked the first address against its destination policy but did not check the follow-up page addresses. [Source](https://github.com/flytohub/flyto-core/security/advisories/GHSA-2mr3-rxrq-238c): GHSA-2mr3-rxrq-238c, Root Cause
- **Reach:** Anyone. The attack arrives in a web response that the module reads, whose next-page link points to an internal address. [Source](https://github.com/flytohub/flyto-core/security/advisories/GHSA-2mr3-rxrq-238c): GHSA-2mr3-rxrq-238c, Root Cause
- **Impact:** Data or action. In a local run, the module fetched a destination outside the allowlist and returned a marker value placed there. [Source](https://github.com/flytohub/flyto-core/security/advisories/GHSA-2mr3-rxrq-238c): GHSA-2mr3-rxrq-238c, Bypass Evidence
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [http.paginate follows server-supplied next-page URLs (Link header / cursor) without SSRF revalidation](https://github.com/flytohub/flyto-core/security/advisories/GHSA-2mr3-rxrq-238c)
- [flytohub/flyto-core fix commit bbb6f1c for http.paginate (dated 2026-07-11; commit message and changelog)](https://github.com/flytohub/flyto-core/commit/bbb6f1cfec22fee1ea0e6ecf1129d7103c85e09f)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
