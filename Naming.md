# Variables
## Class members
### Static
For static members, you should use the prefix `s_`. 

**Example:** `static bool s_Finished;`.

Static pointers should use the prefix `s_p`. 

**Example:** `static float* s_pValues;`

### Non-static
For non-static members, you should use the prefix `m_`.

**Example:** `bool m_Finished;`

Non-static pointers should use the prefix `m_p`

**Example:** `float* m_pValues;`

# Methods
## Getters
Getters should in most cases be const and inline, unless they are big getters. All small getters (usually just returning a member variable) should be written on one line.

**Example:** `inline const float GetValue() const { return m_Value; }`

## Setters
Setters should, just as getters, be marked inline, unless they are big. Just as getters, setters should be written on one line.

**Example:** `inline void SetValue(float val) { m_Value = val; }`
