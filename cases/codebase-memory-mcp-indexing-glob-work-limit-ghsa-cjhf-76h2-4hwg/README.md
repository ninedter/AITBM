# codebase-memory-mcp indexing could stall on repository ignore rules

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** codebase-memory-mcp before 0.10.0, where the indexer consumes repository ignore rules while making a code graph available to an MCP client.

**Outside boundary:** The advisory establishes an availability effect. Real deployment exposure and the impact under each worker configuration remain UNKNOWN.

## Observation

The ignore matcher lacked a bound on backtracking work.

### Observed or reported sequence

1. A
2.  
3. s
4. i
5. n
6. g
7. l
8. e
9.  
10. .
11. g
12. i
13. t
14. i
15. g
16. n
17. o
18. r
19. e
20.  
21. r
22. u
23. l
24. e
25.  
26. c
27. r
28. a
29. f
30. t
31. e
32. d
33.  
34. w
35. i
36. t
37. h
38.  
39. m
40. a
41. n
42. y
43.  
44. w
45. i
46. l
47. d
48. c
49. a
50. r
51. d
52. s
53.  
54. i
55. n
56.  
57. a
58. n
59.  
60. i
61. n
62. d
63. e
64. x
65. e
66. d
67.  
68. r
69. e
70. p
71. o
72. s
73. i
74. t
75. o
76. r
77. y
78. ,
79.  
80. m
81. a
82. t
83. c
84. h
85. e
86. d
87.  
88. a
89. g
90. a
91. i
92. n
93. s
94. t
95.  
96. a
97.  
98. l
99. o
100. n
101. g
102.  
103. p
104. a
105. t
106. h
107. ,
108.  
109. m
110. a
111. d
112. e
113.  
114. t
115. h
116. e
117.  
118. i
119. n
120. d
121. e
122. x
123. e
124. r
125. '
126. s
127.  
128. u
129. n
130. b
131. o
132. u
133. n
134. d
135. e
136. d
137.  
138. b
139. a
140. c
141. k
142. t
143. r
144. a
145. c
146. k
147. i
148. n
149. g
150.  
151. m
152. a
153. t
154. c
155. h
156. e
157. r
158.  
159. d
160. o
161.  
162. e
163. x
164. p
165. o
166. n
167. e
168. n
169. t
170. i
171. a
172. l
173. l
174. y
175.  
176. g
177. r
178. o
179. w
180. i
181. n
182. g
183.  
184. w
185. o
186. r
187. k
188.  
189. a
190. n
191. d
192.  
193. s
194. t
195. a
196. l
197. l
198.  
199. d
200. i
201. s
202. c
203. o
204. v
205. e
206. r
207. y
208. .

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

The case is in scope as a resource-exhaustion defect reached through an agent channel in the documented codebase-memory-mcp before 0.10.0, where the indexer consumes repository ignore rules while making a code graph available to an MCP client. Cn-7 is a candidate route. Deployment evidence and a complete scoring anchor remain UNKNOWN.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–7.9** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-7):** No effective control. The matcher for repository ignore rules had no limit on the backtracking work it could do. [Source](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-cjhf-76h2-4hwg): GHSA-cjhf-76h2-4hwg, Summary
- **Reach:** Anyone. A crafted ignore rule inside a repository that the tool indexes is enough to trigger the stall. [Source](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-cjhf-76h2-4hwg): GHSA-cjhf-76h2-4hwg, Summary
- **Impact:** Degraded. The maintainer reports that indexing could hang, including the server itself in versions before worker isolation. [Source](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-cjhf-76h2-4hwg): GHSA-cjhf-76h2-4hwg, Impact and Patches
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Catastrophic backtracking in .gitignore glob matching lets a repository stall the indexer](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-cjhf-76h2-4hwg)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
