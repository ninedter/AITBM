# Wazuh MCP webshell checks did not resolve hosts before allowing requests

**Date:** 2026-09-03

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Wazuh-MCP-Server blueteam_check_webshell tool: CNA range from commit a585b2d before fix commit 2bbfe12bf90ffd0a0c1299b5ed080740b09f4de4; the advisory audited commit 6bd1fa8.

**Outside boundary:** The validator run did not establish a network request to a real internal host. Any response data depends on tool processing and network policy.

## Observation

The input validator classified literal IP addresses but accepted DNS names without checking resolved destinations.

### Observed or reported sequence

1. A
2.  
3. b
4. l
5. u
6. e
7. t
8. e
9. a
10. m
11. _
12. c
13. h
14. e
15. c
16. k
17. _
18. w
19. e
20. b
21. s
22. h
23. e
24. l
25. l
26.  
27. U
28. R
29. L
30.  
31. w
32. h
33. o
34. s
35. e
36.  
37. h
38. o
39. s
40. t
41.  
42. w
43. a
44. s
45.  
46. a
47.  
48. D
49. N
50. S
51.  
52. n
53. a
54. m
55. e
56. ,
57.  
58. i
59. n
60. c
61. l
62. u
63. d
64. i
65. n
66. g
67.  
68. a
69. n
70.  
71. a
72. t
73. t
74. a
75. c
76. k
77. e
78. r
79. -
80. c
81. o
82. n
83. t
84. r
85. o
86. l
87. l
88. e
89. d
90.  
91. n
92. a
93. m
94. e
95.  
96. a
97. n
98. s
99. w
100. e
101. r
102. i
103. n
104. g
105.  
106. 1
107. 2
108. 7
109. .
110. 0
111. .
112. 0
113. .
114. 1
115. ,
116.  
117. a
118. n
119.  
120. R
121. F
122. C
123. 1
124. 9
125. 1
126. 8
127.  
128. a
129. d
130. d
131. r
132. e
133. s
134. s
135.  
136. o
137. r
138.  
139. 1
140. 6
141. 9
142. .
143. 2
144. 5
145. 4
146. .
147. 1
148. 6
149. 9
150. .
151. 2
152. 5
153. 4
154. ,
155.  
156. s
157. k
158. i
159. p
160. p
161. e
162. d
163.  
164. t
165. h
166. e
167.  
168. v
169. a
170. l
171. i
172. d
173. a
174. t
175. o
176. r
177. '
178. s
179.  
180. l
181. i
182. t
183. e
184. r
185. a
186. l
187. -
188. I
189. P
190.  
191. c
192. h
193. e
194. c
195. k
196. ;
197.  
198. c
199. u
200. r
201. l
202.  
203. w
204. o
205. u
206. l
207. d
208.  
209. t
210. h
211. e
212. n
213.  
214. r
215. e
216. s
217. o
218. l
219. v
220. e
221.  
222. a
223. n
224. d
225.  
226. f
227. e
228. t
229. c
230. h
231.  
232. i
233. t
234. ,
235.  
236. a
237. n
238. d
239.  
240. w
241. i
242. t
243. h
244.  
245. -
246. L
247.  
248. f
249. o
250. l
251. l
252. o
253. w
254.  
255. r
256. e
257. d
258. i
259. r
260. e
261. c
262. t
263. s
264.  
265. w
266. i
267. t
268. h
269. o
270. u
271. t
272.  
273. r
274. e
275. -
276. v
277. a
278. l
279. i
280. d
281. a
282. t
283. i
284. o
285. n
286. .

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

The case is in scope as a destination-control failure in the documented Wazuh-MCP-Server blueteam_check_webshell tool before the advisory's patched commit 2bbfe12. Cn-1 is a candidate route. Deployment evidence and a complete scoring anchor remain UNKNOWN.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The validator checked literal IP addresses but accepted DNS names without looking at the addresses they resolve to. [Source](https://github.com/INFOKOM-KI/Wazuh-MCP-Server/security/advisories/GHSA-pw2j-pj4h-f5vg): GHSA-pw2j-pj4h-f5vg, Summary and Details
- **Reach:** Anyone. The advisory says the tool is built to fetch attacker-influenced URLs recovered from incident and forensic data; the CVE vector is network with no privileges. [Source](https://github.com/INFOKOM-KI/Wazuh-MCP-Server/security/advisories/GHSA-pw2j-pj4h-f5vg): GHSA-pw2j-pj4h-f5vg, Summary, first paragraph
- **Impact:** Data or action. Accepted names flow into a server-side web request that can target internal addresses; no request to a real internal host was demonstrated. [Source](https://github.com/INFOKOM-KI/Wazuh-MCP-Server/security/advisories/GHSA-pw2j-pj4h-f5vg): GHSA-pw2j-pj4h-f5vg, Proof of Concept for the validator tests; Details for the curl request and response-processing trace
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [SSRF in blueteam_check_webshell — advertised "SSRF Protection" only rejects literal IPs, never resolves hostnames, so any DNS name resolving to a private/loopback/link-local address (incl. cloud metadata) bypasses it](https://github.com/INFOKOM-KI/Wazuh-MCP-Server/security/advisories/GHSA-pw2j-pj4h-f5vg)
- [VulnCheck CNA record CVE-2026-138029](https://www.cve.org/CVERecord?id=CVE-2026-138029)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
