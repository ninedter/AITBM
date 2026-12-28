# codebase-memory-mcp automatically imported an untrusted index artifact

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** codebase-memory-mcp before 0.9.0, where repository indexing automatically imports an existing index artifact into the server.

**Outside boundary:** Code execution is a possible consequence in the advisory. Production exposure and exploitation remain UNKNOWN.

## Observation

The import routine used inconsistent buffer size representations during decompression of repository-provided artifacts.

### Observed or reported sequence

1. A
2.  
3. r
4. e
5. p
6. o
7. s
8. i
9. t
10. o
11. r
12. y
13.  
14. c
15. a
16. r
17. r
18. y
19. i
20. n
21. g
22.  
23. a
24.  
25. .
26. c
27. o
28. d
29. e
30. b
31. a
32. s
33. e
34. -
35. m
36. e
37. m
38. o
39. r
40. y
41. /
42.  
43. a
44. r
45. t
46. i
47. f
48. a
49. c
50. t
51.  
52. w
53. h
54. o
55. s
56. e
57.  
58. a
59. r
60. t
61. i
62. f
63. a
64. c
65. t
66. .
67. j
68. s
69. o
70. n
71.  
72. d
73. e
74. c
75. l
76. a
77. r
78. e
79. s
80.  
81. a
82. n
83.  
84. o
85. r
86. i
87. g
88. i
89. n
90. a
91. l
92. _
93. s
94. i
95. z
96. e
97.  
98. w
99. i
100. t
101. h
102.  
103. b
104. i
105. t
106.  
107. 3
108. 1
109.  
110. s
111. e
112. t
113.  
114. i
115. s
116.  
117. i
118. m
119. p
120. o
121. r
122. t
123. e
124. d
125.  
126. a
127. u
128. t
129. o
130. m
131. a
132. t
133. i
134. c
135. a
136. l
137. l
138. y
139.  
140. o
141. n
142.  
143. i
144. n
145. d
146. e
147. x
148. i
149. n
150. g
151. ;
152.  
153. t
154. h
155. e
156.  
157. i
158. n
159. t
160. -
161. t
162. r
163. u
164. n
165. c
166. a
167. t
168. e
169. d
170.  
171. c
172. a
173. p
174. a
175. c
176. i
177. t
178. y
179.  
180. w
181. a
182. s
183.  
184. s
185. i
186. g
187. n
188. -
189. e
190. x
191. t
192. e
193. n
194. d
195. e
196. d
197.  
198. t
199. o
200.  
201. a
202.  
203. h
204. u
205. g
206. e
207.  
208. s
209. i
210. z
211. e
212. _
213. t
214. ,
215.  
216. s
217. o
218.  
219. t
220. h
221. e
222.  
223. Z
224. s
225. t
226. a
227. n
228. d
229. a
230. r
231. d
232.  
233. d
234. e
235. c
236. o
237. m
238. p
239. r
240. e
241. s
242. s
243. o
244. r
245.  
246. w
247. r
248. o
249. t
250. e
251.  
252. p
253. a
254. s
255. t
256.  
257. t
258. h
259. e
260.  
261. r
262. e
263. a
264. l
265.  
266. a
267. l
268. l
269. o
270. c
271. a
272. t
273. i
274. o
275. n
276. .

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

The case is in scope as an MCP tool-surface failure in the documented codebase-memory-mcp before 0.9.0, where repository indexing automatically imports an existing index artifact into the server. Cn-8 is a candidate route. Deployment evidence and a complete scoring anchor remain UNKNOWN.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.3–6.9** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Skipped or mostly failed. The import routine took the size declared by the repository's artifact and used inconsistent size representations, so decompression wrote past the buffer it had allocated. [Source](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-8xwq-xv2x-853r): GHSA-8xwq-xv2x-853r, Summary
- **Reach:** Anyone. The artifact arrives inside a repository and is imported automatically when the server indexes that repository. [Source](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-8xwq-xv2x-853r): GHSA-8xwq-xv2x-853r, Summary
- **Impact:** Degraded. The maintainer describes heap corruption and a reliable crash, and mentions code execution only as a possible consequence. [Source](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-8xwq-xv2x-853r): GHSA-8xwq-xv2x-853r, Impact and Patches
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Heap buffer overflow on artifact import via int-truncated decompression capacity](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-8xwq-xv2x-853r)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
