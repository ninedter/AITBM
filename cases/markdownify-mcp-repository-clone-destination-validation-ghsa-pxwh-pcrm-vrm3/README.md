# markdownify-mcp repository conversion did not enforce clone destination scope

**Date:** 2026-11-25

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** mcp-markdownify-server through 1.1.0, at the git-repo-to-markdown tool's separate repository destination boundary.

**Outside boundary:** The report does not establish repository or credential access in any deployment. The CNA score is shared by the advisory's web and repository paths.

## Observation

The repository URL validator accepted HTTP(S) destinations without checking their network scope and accepted a non-HTTP clone syntax.

### Observed or reported sequence

1. A
2.  
3. g
4. i
5. t
6. -
7. r
8. e
9. p
10. o
11. -
12. t
13. o
14. -
15. m
16. a
17. r
18. k
19. d
20. o
21. w
22. n
23.  
24. r
25. e
26. p
27. o
28. s
29. i
30. t
31. o
32. r
33. y
34.  
35. U
36. R
37. L
38.  
39. w
40. i
41. t
42. h
43.  
44. a
45. n
46.  
47. h
48. t
49. t
50. p
51. (
52. s
53. )
54. :
55. /
56. /
57.  
58. s
59. c
60. h
61. e
62. m
63. e
64.  
65. n
66. a
67. m
68. i
69. n
70. g
71.  
72. a
73. n
74.  
75. i
76. n
77. t
78. e
79. r
80. n
81. a
82. l
83.  
84. h
85. o
86. s
87. t
88.  
89. p
90. a
91. s
92. s
93. e
94. d
95.  
96. v
97. a
98. l
99. i
100. d
101. a
102. t
103. e
104. R
105. e
106. p
107. o
108. U
109. r
110. l
111. (
112. )
113. ,
114.  
115. w
116. h
117. i
118. c
119. h
120.  
121. c
122. h
123. e
124. c
125. k
126. e
127. d
128.  
129. o
130. n
131. l
132. y
133.  
134. t
135. h
136. e
137.  
138. s
139. c
140. h
141. e
142. m
143. e
144.  
145. w
146. i
147. t
148. h
149. o
150. u
151. t
152.  
153. p
154. r
155. i
156. v
157. a
158. t
159. e
160. -
161. I
162. P
163.  
164. o
165. r
166.  
167. D
168. N
169. S
170.  
171. c
172. h
173. e
174. c
175. k
176. s
177. ;
178.  
179. s
180. c
181. p
182. -
183. s
184. t
185. y
186. l
187. e
188.  
189. S
190. S
191. H
192.  
193. s
194. h
195. o
196. r
197. t
198. h
199. a
200. n
201. d
202.  
203. s
204. u
205. c
206. h
207.  
208. a
209. s
210.  
211. g
212. i
213. t
214. @
215. h
216. o
217. s
218. t
219. :
220. p
221. a
222. t
223. h
224.  
225. o
226. r
227.  
228. h
229. o
230. s
231. t
232. :
233. p
234. a
235. t
236. h
237.  
238. w
239. a
240. s
241.  
242. a
243. l
244. s
245. o
246.  
247. a
248. c
249. c
250. e
251. p
252. t
253. e
254. d
255.  
256. w
257. i
258. t
259. h
260. o
261. u
262. t
263.  
264. b
265. l
266. o
267. c
268. k
269. i
270. n
271. g
272.  
273. n
274. o
275. n
276. -
277. H
278. T
279. T
280. P
281. (
282. S
283. )
284.  
285. a
286. c
287. c
288. e
289. s
290. s
291. .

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

The case is in scope as a destination-control failure in the documented mcp-markdownify-server through 1.1.0, at the git-repo-to-markdown tool's separate repository destination boundary. Cn-1 is a candidate route. Deployment evidence and a complete scoring anchor remain UNKNOWN.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The repository address validator checked only the scheme and never applied the destination checks that the fix later extended to this path. [Source](https://github.com/zcaceres/markdownify-mcp/security/advisories/GHSA-pxwh-pcrm-vrm3): GHSA-pxwh-pcrm-vrm3, Summary, item 3
- **Reach:** Anyone. The advisory's published severity vector rates the flaw as reachable over the network with no privileges and user interaction. [Source](https://github.com/zcaceres/markdownify-mcp/security/advisories/GHSA-pxwh-pcrm-vrm3): GHSA-pxwh-pcrm-vrm3, Severity, CVSS 3.1 vector
- **Impact:** Data or action. The clone tool accepts addresses on internal hosts, directing the server to destinations outside its intended network scope. [Source](https://github.com/zcaceres/markdownify-mcp/security/advisories/GHSA-pxwh-pcrm-vrm3): GHSA-pxwh-pcrm-vrm3, Summary, item 3
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [SSRF protection bypass in validateUrl() and validateRepoUrl() via DNS hostnames, IPv6/IPv4-mapped IPv6 literals, and scp-style SSH shorthand](https://github.com/zcaceres/markdownify-mcp/security/advisories/GHSA-pxwh-pcrm-vrm3)
- [VulnCheck CNA record CVE-2026-137308](https://www.cve.org/CVERecord?id=CVE-2026-137308)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
