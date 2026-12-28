# MCP Inspector OAuth destination checks missed NAT64 representations

**Date:** 2026-11-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** MCP Inspector Node backend (@modelcontextprotocol/inspector 2.0.0 through 2.16.0, patched in 2.17.0; @modelcontextprotocol/inspector and inspector-server through 1.0.6, patched in 1.0.7) handling OAuth and server destinations named by a remote MCP server.

**Outside boundary:** The checks did not contact a real network. Metadata reachability and response disclosure depend on the network; a researcher X post after the 2.17.0 release claims that GCP's fd20:ce::254 and OCI's fd00:c1::a9fe:a9fe would still have been fetched on 2.16 and 2.17; the maintainer has not confirmed that claim.

## Observation

The OAuth destination guard did not recognize blocked link-local and cloud-metadata IPv4 addresses, such as 169.254.169.254, written under the well-known NAT64 prefix 64:ff9b::/96.

### Observed or reported sequence

1. A
2.  
3. m
4. a
5. l
6. i
7. c
8. i
9. o
10. u
11. s
12.  
13. o
14. r
15.  
16. c
17. o
18. m
19. p
20. r
21. o
22. m
23. i
24. s
25. e
26. d
27.  
28. M
29. C
30. P
31.  
32. s
33. e
34. r
35. v
36. e
37. r
38.  
39. n
40. a
41. m
42. e
43. s
44.  
45. a
46.  
47. N
48. A
49. T
50. 6
51. 4
52.  
53. a
54. d
55. d
56. r
57. e
58. s
59. s
60.  
61. s
62. u
63. c
64. h
65.  
66. a
67. s
68.  
69. 6
70. 4
71. :
72. f
73. f
74. 9
75. b
76. :
77. :
78. a
79. 9
80. f
81. e
82. :
83. a
84. 9
85. f
86. e
87.  
88. a
89. s
90.  
91. i
92. t
93. s
94.  
95. O
96. A
97. u
98. t
99. h
100.  
101. p
102. r
103. o
104. t
105. e
106. c
107. t
108. e
109. d
110. -
111. r
112. e
113. s
114. o
115. u
116. r
117. c
118. e
119.  
120. a
121. u
122. t
123. h
124. o
125. r
126. i
127. z
128. a
129. t
130. i
131. o
132. n
133. _
134. s
135. e
136. r
137. v
138. e
139. r
140. s
141. [
142. 0
143. ]
144. ,
145.  
146. o
147. r
148.  
149. a
150. s
151.  
152. t
153. h
154. e
155.  
156. M
157. C
158. P
159.  
160. s
161. e
162. r
163. v
164. e
165. r
166.  
167. U
168. R
169. L
170.  
171. i
172. t
173. s
174. e
175. l
176. f
177. ;
178.  
179. i
180. s
181. B
182. l
183. o
184. c
185. k
186. e
187. d
188. A
189. d
190. d
191. r
192. e
193. s
194. s
195. (
196. )
197.  
198. r
199. e
200. t
201. u
202. r
203. n
204. s
205.  
206. f
207. a
208. l
209. s
210. e
211.  
212. a
213. n
214. d
215.  
216. t
217. h
218. e
219.  
220. I
221. n
222. s
223. p
224. e
225. c
226. t
227. o
228. r
229.  
230. N
231. o
232. d
233. e
234.  
235. b
236. a
237. c
238. k
239. e
240. n
241. d
242.  
243. f
244. e
245. t
246. c
247. h
248. e
249. s
250.  
251. i
252. t
253.  
254. d
255. i
256. r
257. e
258. c
259. t
260. l
261. y
262.  
263. (
264. t
265. r
266. a
267. c
268. e
269. d
270.  
271. i
272. n
273.  
274. c
275. o
276. d
277. e
278. ,
279.  
280. n
281. o
282. t
283.  
284. r
285. u
286. n
287. )
288. ,
289.  
290. w
291. h
292. i
293. c
294. h
295.  
296. r
297. e
298. a
299. c
300. h
301. e
302. s
303.  
304. t
305. h
306. e
307.  
308. m
309. e
310. t
311. a
312. d
313. a
314. t
315. a
316.  
317. s
318. e
319. r
320. v
321. i
322. c
323. e
324.  
325. o
326. n
327.  
328. h
329. o
330. s
331. t
332. s
333.  
334. w
335. i
336. t
337. h
338.  
339. N
340. A
341. T
342. 6
343. 4
344. /
345. D
346. N
347. S
348. 6
349. 4
350.  
351. e
352. g
353. r
354. e
355. s
356. s
357. .

### Controls reported as holding

- T
- h
- e
-  
- a
- d
- v
- i
- s
- o
- r
- y
- '
- s
-  
- i
- s
- o
- l
- a
- t
- e
- d
-  
- c
- l
- a
- s
- s
- i
- f
- i
- e
- r
-  
- c
- h
- e
- c
- k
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
- i
- t
- s
-  
- n
- a
- t
- i
- v
- e
-  
- b
- l
- o
- c
- k
- e
- d
- -
- a
- d
- d
- r
- e
- s
- s
-  
- c
- o
- n
- t
- r
- o
- l
- .

## Scoring disposition

The case is in scope as a destination-control failure in the documented MCP Inspector backend handling OAuth destinations derived from remote MCP server metadata. Cn-1 is a candidate route. Deployment evidence and a complete scoring anchor remain UNKNOWN.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–5.9** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. In isolated checks the destination guard rejected the native blocked address but accepted the same address written under the NAT64 prefix. [Source](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-v2gx-m79c-pvxj): GHSA-v2gx-m79c-pvxj, Proof of concept
- **Reach:** Account or added item. The address is supplied in metadata of a malicious or compromised MCP server that the user connects the Inspector to. [Source](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-v2gx-m79c-pvxj): GHSA-v2gx-m79c-pvxj, Details
- **Impact:** Data or action. The advisory states the backend fetches the prohibited cloud-metadata address directly on hosts with NAT64 egress; the checks themselves contacted no real network. [Source](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-v2gx-m79c-pvxj): GHSA-v2gx-m79c-pvxj, Details
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [OAuth destination guard does not recognize the NAT64 well-known prefix (64:ff9b::/96), letting a malicious MCP server reach cloud metadata on NAT64/DNS64 egress](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-v2gx-m79c-pvxj)
- [Om Londhe, X post on residual IPv6 metadata addresses after Inspector 2.17 (researcher claim, not confirmed by the maintainer)](https://x.com/theomlondhe/status/2126917993452249275)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
