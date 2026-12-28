# codebase-memory-mcp graph queries could exceed projection memory bounds

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** codebase-memory-mcp before 0.9.0, at the query_graph tool boundary used by MCP clients and agents.

**Outside boundary:** The advisory does not establish exploitability beyond the stated crash and possible layout-dependent effects. Production exposure and exploitation remain UNKNOWN.

## Observation

The query executor could accept more projection items than its fixed storage accommodated.

### Observed or reported sequence

1. A
2.  
3. C
4. y
5. p
6. h
7. e
8. r
9.  
10. q
11. u
12. e
13. r
14. y
15.  
16. w
17. r
18. i
19. t
20. t
21. e
22. n
23.  
24. t
25. h
26. r
27. o
28. u
29. g
30. h
31.  
32. t
33. h
34. e
35.  
36. q
37. u
38. e
39. r
40. y
41. _
42. g
43. r
44. a
45. p
46. h
47.  
48. t
49. o
50. o
51. l
52.  
53. w
54. i
55. t
56. h
57.  
58. m
59. o
60. r
61. e
62.  
63. t
64. h
65. a
66. n
67.  
68. 3
69. 2
70.  
71. p
72. r
73. o
74. j
75. e
76. c
77. t
78. i
79. o
80. n
81.  
82. i
83. t
84. e
85. m
86. s
87.  
88. i
89. n
90.  
91. a
92.  
93. R
94. E
95. T
96. U
97. R
98. N
99.  
100. o
101. r
102.  
103. W
104. I
105. T
106. H
107.  
108. c
109. l
110. a
111. u
112. s
113. e
114.  
115. m
116. a
117. d
118. e
119.  
120. t
121. h
122. e
123.  
124. p
125. r
126. o
127. j
128. e
129. c
130. t
131. i
132. o
133. n
134.  
135. e
136. x
137. e
138. c
139. u
140. t
141. o
142. r
143. s
144.  
145. w
146. r
147. i
148. t
149. e
150.  
151. p
152. a
153. s
154. t
155.  
156. f
157. i
158. x
159. e
160. d
161.  
162. 3
163. 2
164. -
165. e
166. l
167. e
168. m
169. e
170. n
171. t
172.  
173. s
174. t
175. a
176. c
177. k
178.  
179. a
180. r
181. r
182. a
183. y
184. s
185. .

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

The advisory is in scope because the input comes through an MCP tool used by agents. A current sub-metric route for this projection memory-safety defect remains unestablished.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **2.6–7.9** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-7):** No effective control. The query executor put no limit on the number of returned items, so a long list was written past its fixed storage. [Source](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-vpgh-g3jg-ggx9): GHSA-vpgh-g3jg-ggx9, Summary and Impact
- **Reach:** Anyone. The maintainer says any caller of query_graph can reach the flaw, including an agent whose queries are influenced by untrusted content. [Source](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-vpgh-g3jg-ggx9): GHSA-vpgh-g3jg-ggx9, Impact
- **Impact:** Degraded. The maintainer describes stack memory corruption and a reliable crash of the server. [Source](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-vpgh-g3jg-ggx9): GHSA-vpgh-g3jg-ggx9, Impact and Patches
- **Sub-metric match:** No current sub-metric measures this failure. The one named here is only the closest.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Stack out-of-bounds write in query_graph projection handling](https://github.com/DeusData/codebase-memory-mcp/security/advisories/GHSA-vpgh-g3jg-ggx9)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
