# Skyvern browser egress could allow unresolved destinations

**Date:** 2026-10-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Skyvern browser navigation at the reported v1.0.56 revision, where worker and browser can resolve names differently.

**Outside boundary:** No affected cloud deployment is identified. Proxy enforcement and browser network reachability are deployment-dependent.

## Observation

The worker egress policy treated a DNS failure as permission to proceed.

### Observed or reported sequence

1. A
2.  
3. d
4. e
5. s
6. t
7. i
8. n
9. a
10. t
11. i
12. o
13. n
14.  
15. n
16. a
17. m
18. e
19.  
20. t
21. h
22. e
23.  
24. w
25. o
26. r
27. k
28. e
29. r
30.  
31. c
32. o
33. u
34. l
35. d
36.  
37. n
38. o
39. t
40.  
41. r
42. e
43. s
44. o
45. l
46. v
47. e
48. ,
49.  
50. s
51. u
52. c
53. h
54.  
55. a
56. s
57.  
58. a
59.  
60. s
61. p
62. l
63. i
64. t
65. -
66. h
67. o
68. r
69. i
70. z
71. o
72. n
73.  
74. n
75. a
76. m
77. e
78.  
79. w
80. h
81. o
82. s
83. e
84.  
85. i
86. n
87. t
88. e
89. r
90. n
91. a
92. l
93.  
94. A
95.  
96. r
97. e
98. c
99. o
100. r
101. d
102.  
103. o
104. n
105. l
106. y
107.  
108. t
109. h
110. e
111.  
112. b
113. r
114. o
115. w
116. s
117. e
118. r
119. '
120. s
121.  
122. r
123. e
124. s
125. o
126. l
127. v
128. e
129. r
130.  
131. s
132. e
133. e
134. s
135. ,
136.  
137. m
138. a
139. d
140. e
141.  
142. c
143. l
144. a
145. s
146. s
147. i
148. f
149. y
150. _
151. u
152. r
153. l
154. (
155. )
156.  
157. r
158. e
159. t
160. u
161. r
162. n
163.  
164. N
165. o
166. n
167. e
168.  
169. a
170. n
171. d
172.  
173. p
174. a
175. s
176. s
177. e
178. d
179.  
180. v
181. a
182. l
183. i
184. d
185. a
186. t
187. e
188. _
189. n
190. a
191. v
192. i
193. g
194. a
195. t
196. i
197. o
198. n
199. _
200. d
201. e
202. s
203. t
204. i
205. n
206. a
207. t
208. i
209. o
210. n
211. ;
212.  
213. t
214. h
215. e
216.  
217. b
218. r
219. o
220. w
221. s
222. e
223. r
224.  
225. t
226. h
227. e
228. n
229.  
230. r
231. e
232. s
233. o
234. l
235. v
236. e
237. d
238.  
239. t
240. h
241. e
242.  
243. n
244. a
245. m
246. e
247.  
248. i
249. t
250. s
251. e
252. l
253. f
254.  
255. a
256. n
257. d
258.  
259. r
260. e
261. a
262. c
263. h
264. e
265. d
266.  
267. t
268. h
269. e
270.  
271. i
272. n
273. t
274. e
275. r
276. n
277. a
278. l
279.  
280. s
281. e
282. r
283. v
284. i
285. c
286. e
287. .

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
-  
- o
- b
- s
- e
- r
- v
- e
- d
-  
- r
- e
- j
- e
- c
- t
- i
- o
- n
-  
- o
- f
-  
- a
-  
- l
- i
- t
- e
- r
- a
- l
-  
- l
- o
- o
- p
- b
- a
- c
- k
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
- a
- n
- d
-  
- f
- a
- i
- l
- e
- d
-  
- n
- a
- v
- i
- g
- a
- t
- i
- o
- n
-  
- w
- h
- e
- n
-  
- t
- h
- e
-  
- b
- r
- o
- w
- s
- e
- r
-  
- a
- l
- s
- o
-  
- l
- a
- c
- k
- e
- d
-  
- a
-  
- D
- N
- S
-  
- a
- n
- s
- w
- e
- r
- .

## Scoring disposition

The case is in scope as a destination-control failure in the documented Skyvern browser navigation at the reported v1.0.56 revision, where worker and browser can resolve names differently. Cn-1 is a candidate route. Deployment evidence and a complete scoring anchor remain UNKNOWN.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2 (range 4.1–7.2 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Skipped or mostly failed. The egress policy returned its allow value when the worker could not resolve a name, so the address the browser later resolved was never checked. [Source](https://github.com/Skyvern-AI/skyvern/issues/9010): Skyvern issue 9010, Summary
- **Reach:** Not stated. The report does not say who can supply the unresolved destination name or what access that person needs. [Source](https://github.com/Skyvern-AI/skyvern/issues/9010): Skyvern issue 9010, Summary
- **Impact:** Data or action. In the reporter's local test, a browser with a different resolver reached a private test service and returned its page. [Source](https://github.com/Skyvern-AI/skyvern/issues/9010): Skyvern issue 9010, Reproduction
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Skyvern's browser egress policy fails open on DNS resolution failure, granting unauthorized access to internal services](https://github.com/Skyvern-AI/skyvern/issues/9010)
- [Skyvern maintainer fix PR #9013](https://github.com/Skyvern-AI/skyvern/pull/9013)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
