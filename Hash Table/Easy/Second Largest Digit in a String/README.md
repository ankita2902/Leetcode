# Second Largest Digit in a String

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Easy |
| **Language** | cpp |
| **Solved On** | January 2, 2027 |
| **Link** | [View Problem](https://leetcode.com/problems/second-largest-digit-in-a-string/) |
| **Runtime** | 0 ms |
| **Memory** | 9.3 MB |

## Problem Description

<p>Given an alphanumeric string <code>s</code>, return <em>the <strong>second largest</strong> numerical digit that appears in </em><code>s</code><em>, or </em><code>-1</code><em> if it does not exist</em>.</p>

<p>An <strong>alphanumeric</strong><strong> </strong>string is a string consisting of lowercase English letters and digits.</p>

<p>&nbsp;</p>
<p><span class="float-right -my-0.5 ml-2 inline-flex select-none items-center" data-example-lang-controls=""><span role="group" class="inline-flex h-6 items-center rounded-sd-md bg-sd-muted p-0.5" data-example-lang-toggle=""><button type="button" aria-pressed="true" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-sd-border bg-sd-background text-sd-foreground">Original</button><button type="button" aria-pressed="false" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-transparent text-sd-muted-foreground hover:text-sd-foreground">C++</button></span></span><strong class="example">Example 1:</strong></p>

<pre><strong>Input:</strong> s = "dfa12321afd"
<strong>Output:</strong> 2
<strong>Explanation:</strong> The digits that appear in s are [1, 2, 3]. The second largest digit is 2.
</pre>

<p><strong class="example">Example 2:</strong></p>

<pre><strong>Input:</strong> s = "abc1111"
<strong>Output:</strong> -1
<strong>Explanation:</strong> The digits that appear in s are [1]. There is no second largest digit. 
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= s.length &lt;= 500</code></li>
	<li><code>s</code> consists of only lowercase English letters and digits.</li>
</ul>


##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: [C++] 0ms Linear Time, Constant Space (no Sets) Solution
**Author**: [@Ajna](https://leetcode.com/Ajna/)
**Upvotes**: 21 👍
**Link**: [View Original Post](https://leetcode.com/problems/second-largest-digit-in-a-string/solutions/1118925/)

---

Nice problem; we might be tempted to use a set, but that would be rather wasteful, since we only need to store at best 2 values.

And so we will do the things the *hard* way.

To do so, we will declare `res`, an array of 2 elements, both initially set to be `-1`.

Then, time to parse each character `c` of `s` and:
* check if it is a numerical character, in which case:
	* normalise its value to be in the `0 - 9` range, the one we will be working on;
	* update `res`:
		* if `c > ress[0]`, we will shift the current value of `res[0]` to `res[1]` and update the first with `c`;
		* the second part is trickier: we need to check if `c > res[1]`, but only if `c != res[0]`, since we do not consider duplicated digits, and, if so, update that too.

Once done, we can retun `res[i]` and be done :)

The code:

```cpp
class Solution {
public:
    int secondHighest(string s) {
        // support variables
        int res[2] = {-1, -1};
        // parsing s
        for (char c: s) {
            // considering only numerical characters
            if (c >= \'0\' && c <= \'9\') {
                // normalising c
                c -= \'0\';
                // updating res
                if (c > res[0]) {
                    res[1] = res[0];
                    res[0] = c;
                } else if (c != res[0] && c > res[1]) res[1] = c;
            }
        }
        return res[1];
    }
};
```

</details>
