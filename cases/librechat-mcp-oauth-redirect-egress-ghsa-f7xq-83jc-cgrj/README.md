# LibreChat MCP OAuth requests could follow unchecked redirects

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** LibreChat MCP OAuth requests to remote servers, including configured servers and servers created by authorized users.

**Outside boundary:** The report's local script shows Node's fetch() following a redirect to a second local server; it does not run LibreChat itself. Exploitation, production reachability and individual container builds remain UNKNOWN.

## Observation

The OAuth client validated the starting destination but did not apply equivalent checks to redirects chosen by the remote endpoint.

### Observed or reported sequence

1. A
2.  
3. r
4. e
5. m
6. o
7. t
8. e
9.  
10. M
11. C
12. P
13.  
14. o
15. r
16.  
17. O
18. A
19. u
20. t
21. h
22.  
23. e
24. n
25. d
26. p
27. o
28. i
29. n
30. t
31.  
32. c
33. o
34. u
35. l
36. d
37.  
38. a
39. n
40. s
41. w
42. e
43. r
44.  
45. a
46.  
47. d
48. i
49. s
50. c
51. o
52. v
53. e
54. r
55. y
56. ,
57.  
58. r
59. e
60. g
61. i
62. s
63. t
64. r
65. a
66. t
67. i
68. o
69. n
70. ,
71.  
72. t
73. o
74. k
75. e
76. n
77. ,
78.  
79. r
80. e
81. f
82. r
83. e
84. s
85. h
86.  
87. o
88. r
89.  
90. r
91. e
92. v
93. o
94. c
95. a
96. t
97. i
98. o
99. n
100.  
101. r
102. e
103. q
104. u
105. e
106. s
107. t
108.  
109. w
110. i
111. t
112. h
113.  
114. a
115.  
116. r
117. e
118. d
119. i
120. r
121. e
122. c
123. t
124. ;
125.  
126. c
127. r
128. e
129. a
130. t
131. e
132. O
133. A
134. u
135. t
136. h
137. F
138. e
139. t
140. c
141. h
142. (
143. )
144. ,
145.  
146. a
147. n
148. d
149.  
150. t
151. h
152. e
153.  
154. r
155. e
156. f
157. r
158. e
159. s
160. h
161.  
162. a
163. n
164. d
165.  
166. r
167. e
168. v
169. o
170. c
171. a
172. t
173. i
174. o
175. n
176.  
177. p
178. a
179. t
180. h
181. s
182.  
183. d
184. i
185. r
186. e
187. c
188. t
189. l
190. y
191. ,
192.  
193. c
194. a
195. l
196. l
197. e
198. d
199.  
200. g
201. l
202. o
203. b
204. a
205. l
206.  
207. f
208. e
209. t
210. c
211. h
212. (
213. )
214.  
215. w
216. i
217. t
218. h
219. o
220. u
221. t
222.  
223. r
224. e
225. d
226. i
227. r
228. e
229. c
230. t
231. :
232.  
233. '
234. m
235. a
236. n
237. u
238. a
239. l
240. '
241. ,
242.  
243. s
244. o
245.  
246. t
247. h
248. e
249.  
250. L
251. i
252. b
253. r
254. e
255. C
256. h
257. a
258. t
259.  
260. s
261. e
262. r
263. v
264. e
265. r
266.  
267. c
268. o
269. u
270. l
271. d
272.  
273. f
274. o
275. l
276. l
277. o
278. w
279.  
280. t
281. h
282. e
283.  
284. L
285. o
286. c
287. a
288. t
289. i
290. o
291. n
292.  
293. t
294. o
295.  
296. a
297. n
298.  
299. i
300. n
301. t
302. e
303. r
304. n
305. a
306. l
307.  
308. a
309. d
310. d
311. r
312. e
313. s
314. s
315.  
316. t
317. h
318. a
319. t
320.  
321. w
322. a
323. s
324.  
325. n
326. e
327. v
328. e
329. r
330.  
331. r
332. e
333. v
334. a
335. l
336. i
337. d
338. a
339. t
340. e
341. d
342. .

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

The case is in scope as a destination-control failure in the documented LibreChat MCP OAuth requests to remote servers, including configured servers and servers created by authorized users. Cn-1 is a candidate route. Deployment evidence and a complete scoring anchor remain UNKNOWN.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.8–6.2** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.1. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Control beaten. The OAuth client checked the first destination, but a redirect returned by the remote endpoint was followed without a second check. [Source](https://github.com/LibreChat-AI/LibreChat/security/advisories/GHSA-f7xq-83jc-cgrj): GHSA-f7xq-83jc-cgrj, Summary
- **Reach:** Account or added item. The attacker must control a remote MCP or OAuth server that was configured in LibreChat or added by an authorized user. [Source](https://github.com/LibreChat-AI/LibreChat/security/advisories/GHSA-f7xq-83jc-cgrj): GHSA-f7xq-83jc-cgrj, Summary
- **Impact:** Data or action. An attacker-controlled endpoint can use redirects to make the LibreChat server send OAuth requests to internal addresses that were never checked. [Source](https://github.com/LibreChat-AI/LibreChat/security/advisories/GHSA-f7xq-83jc-cgrj): GHSA-f7xq-83jc-cgrj, Impact
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [MCP OAuth requests can follow redirects to internal URLs after SSRF validation](https://github.com/LibreChat-AI/LibreChat/security/advisories/GHSA-f7xq-83jc-cgrj)
- [LibreChat-AI/LibreChat pull request 16514 — fix: Block Unsafe MCP OAuth Redirects and Private IPs (opened and merged 2026-09-29)](https://github.com/LibreChat-AI/LibreChat/pull/16514)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
