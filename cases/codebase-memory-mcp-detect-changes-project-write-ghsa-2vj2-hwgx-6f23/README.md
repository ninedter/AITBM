# codebase-memory-mcp change detection could write outside the project

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** codebase-memory-mcp before 0.9.0, where the MCP detect_changes tool passes a caller-supplied revision to Git.

**Outside boundary:** Writes depend on process permissions. The report establishes the file integrity effect; code execution and actual deployments remain UNKNOWN.

## Observation

The server treated a tool argument as a revision without fully separating revision data from Git options.

### Observed or reported sequence

1. A
2.  
3. d
4. e
5. t
6. e
7. c
8. t
9. _
10. c
11. h
12. a
13. n
14. g
15. e
16. s
17.  
18. b
19. a
20. s
21. e
22. _
23. b
24. r
25. a
26. n
27. c
28. h
29.  
30. v
31. a
32. l
33. u
34. e
35.  
36. s
37. h
38. a
39. p
40. e
41. d
42.  
43. l
44. i
45. k
46. e
47.  
48. a
49.  
50. G
51. i
52. t
53.  
54. o
55. p
56. t
57. i
58. o
59. n
60. ,
61.  
62. s
63. u
64. c
65. h
66.  
67. a
68. s
69.  
70. -
71. -
72. o
73. u
74. t
75. p
76. u
77. t
78. =
79. \<
80. p
81. a
82. t
83. h
84. \>
85. ,
86.  
87. p
88. a
89. s
90. s
91. e
92. d
93.  
94. t
95. h
96. e
97.  
98. s
99. h
100. e
101. l
102. l
103. -
104. m
105. e
106. t
107. a
108. c
109. h
110. a
111. r
112. a
113. c
114. t
115. e
116. r
117.  
118. c
119. h
120. e
121. c
122. k
123.  
124. a
125. n
126. d
127.  
128. w
129. a
130. s
131.  
132. p
133. l
134. a
135. c
136. e
137. d
138.  
139. i
140. n
141.  
142. t
143. h
144. e
145.  
146. r
147. e
148. v
149. i
150. s
151. i
152. o
153. n
154.  
155. p
156. o
157. s
158. i
159. t
160. i
161. o
162. n
163.  
164. o
165. f
166.  
167. g
168. i
169. t
170.  
171. d
172. i
173. f
174. f
175. ,
176.  
177. s
178. o
179.  
180. G
181. i
182. t
183.  
184. w
185. r
186. o
187. t
188. e
189.  
190. i
191. t
192. s
193.  
194. d
195. i
196. f
197. f
198.  
199. t
200. o
201.  
202. a
203.  
204. c
205. a
206. l
207. l
208. e
209. r
210. -
211. c
212. h
213. o
214. s
215. e
216. n
217.  
218. f
219. i
220. l
221. e
222. .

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

The case is in scope as an MCP tool-surface failure in the documented codebase-memory-mcp before 0.9.0, where the MCP detect_changes tool passes a caller-supplied revision to Git. Cn-1 is a candidate route. Deployment evidence and a complete scoring anchor remain UNKNOWN.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.0–3.9** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The branch argument was checked for shell metacharacters but not for a leading dash, so a value shaped like a Git option passed and reached Git. [Source](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-2vj2-hwgx-6f23): GHSA-2vj2-hwgx-6f23, Summary
- **Reach:** Local or privileged. The advisory's severity vector marks the attack as local with low privileges and no user interaction, and the text names only a caller of the tool. [Source](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-2vj2-hwgx-6f23): GHSA-2vj2-hwgx-6f23: Severity CVSS 3.1 vector (AV:L, PR:L, UI:N); Impact
- **Impact:** Data or action. The maintainer reports a demonstrated creation or overwrite of a file with diff output at a path chosen by the caller. [Source](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-2vj2-hwgx-6f23): GHSA-2vj2-hwgx-6f23, Impact and Patches
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [git option injection through base_branch in detect_changes allows writing a file outside the project](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-2vj2-hwgx-6f23)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
