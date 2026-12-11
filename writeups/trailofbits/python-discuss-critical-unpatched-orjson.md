# python-discuss-critical-unpatched-orjson

- **Source URL:** https://discuss.python.org/t/critical-unpatched-vulnerabilities-in-orjson/110563
- **Fetched:** 2026-12-11
- **Researcher:** trailofbits
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Please be advised that there are significant vulnerabilities in orjson, a widely used JSON parser for Python:

Per that blog post, users are recommended to migrate away from orjson immediately, at least until the upstream resolves the vulnerabilities. Depending on how deeply orjson is integrated into your codebase, there are several options:

Trail of Bits is maintaining a temporary fork, meteorjson, that patches the known vulnerabilities. Users may be able to switch to it as a drop-in alternative.

Python’s own json module is mature and not susceptible to the same vulnerabilities.

Pydantic’s jiter is a high-performance JSON parser that can be used either directly or transitively via Pydantic itself.

Also, please note that you may depend on orjson transitively, even if you do not directly depend on it. Auditing your transitive dependencies for usage is strongly recommended.

(It’s tempting to think “it’s JSON, how bad could it be” with respect to these vulnerabilities. Do not make that mistake! These are severe vulnerabilities, and systems that accept arbitrary JSON e.g. REST APIs are almost certainly vulnerable to them in some form.)

Thank you very much for the work on this, including coming up with a compatible fork!

In conda-forge, we took the somewhat unusual step of shipping the meteorjson implementation also for people installing orjson, which however seemed justified given the negligent upstream behaviour. At least, that means that people will get the fixed version simply by updating their environment (installing meteorjson remains possible as well, and achieves the same result).
