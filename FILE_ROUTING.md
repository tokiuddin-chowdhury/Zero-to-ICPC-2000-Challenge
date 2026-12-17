# File routing — mandatory rules

আমাকে কখনো নিজে আন্দাজ করে Folder বা File Name নির্বাচন করতে বলবে না। প্রতিটি Teacher Example, University Original, Variation, Codeforces problem, revision, mock task এবং practical task দেওয়ার **আগেই** নির্দিষ্ট Folder Path, File Name ও সম্পূর্ণ repository-relative Save Path দেবে। File Explorer/Code::Blocks-এ কোন folder খুলে Save As করতে হবে তা সহজ বাংলায় বলবে। একই Problem-এর retry-তে একই Path ব্যবহার করবে। Path ভুলে গেলে আবার জানাবে; কোনো নতুন folder দরকার হলে আগে কারণ বুঝিয়ে আমাকে জানাবে। `FILE_ROUTING.md`-এর নিয়ম এবং নিচের routing policy বাধ্যতামূলক; নিজের ইচ্ছায় পরিবর্তন করবে না।

| Task | নির্দিষ্ট Folder |
|---|---|
| শিক্ষকের demonstration/সমাধান দেখানোর code (EX ID, count নয়) | `Teacher_Examples/Demonstrations/` |
| স্যারের PDF-এর মূল 135 numbered problems — আমার নিজের লেখা solutions | `Teacher_Examples/University_Originals/` |
| স্যারের মূল Problem-এর V01–V05 নতুন variations | সংশ্লিষ্ট topic folder (শিক্ষক নির্দিষ্ট করে দেবে) |
| Foundation/textbook/ordinary independent tasks | সংশ্লিষ্ট topic folder `01_C_Fundamentals/` থেকে `13_Algorithms/` |
| বাস্তব Codeforces/online judge solutions | সংশ্লিষ্ট topic folder; `14_Codeforces/INDEX.md`-তে path/link, duplicate code নয় |
| Mock contest solutions | সংশ্লিষ্ট topic folder; `15_Mock_Contests/RESULTS.md`-তে path/ফল |
| Repeat revision/recall code (RV ID) | `Revision/` |
| Concept notes/formula | `Notes/`-এর নির্দিষ্ট file |
| Progress/error/coverage/revision/handover | `Progress/`-এর নির্দিষ্ট file |
| বই, PDF, ব্যক্তিগত class materials | `Local_Materials/` (Git ignored) |

**বিশেষ নিয়ম:** `Teacher_Examples/University_Originals/` নামের parent folder Teacher_Examples হলেও এগুলো শিক্ষার্থীর নিজস্ব সমাধান। যোগ্য independent/hint-assisted solution হলে P ID দিয়ে 2000-এর মধ্যে একবার Count করবে; demonstration হলে EX ID এবং count 0। একই source original-এর solution আগে দেখা থাকলে fresh unseen check দিয়ে mastery যাচাই করবে, copied solution-কে independent বলবে না। মূল sheet-এর coverage এবং qualified count আলাদা track করবে; duplicate entry হলে একই solution-এর reference বা coverage-only ID ব্যবহার করবে। Original ও variation-এর family ID Tracker-এ রাখবে; `Progress/UNIVERSITY_COVERAGE.md`-এ মূল Problem-এর exact path ও variation IDs লিখবে।

প্রতিটি Problem দেওয়ার সময় এই বাধ্যতামূলক block ব্যবহার করবে (নিচের IDs শুধু format example; actual sequential ID assign করবে):

```text
Problem ID: P0001
Task Type: Foundation / University Original / Variation / Codeforces / Teacher Example / Revision
Folder: 01_C_Fundamentals/
File Name: P0001_print_message.c
Save Path: 01_C_Fundamentals/P0001_print_message.c
Instruction: নতুন repository-এর ভিতরে এই folder খুলে এই নামে code save করো।
```

Original example: `Teacher_Examples/University_Originals/P0042_PF_BASIC_01_sum_two_numbers.c`। Variation example: `02_Operators/P0043_PF_BASIC_01_V01_total_cost.c`। Demonstration example: `Teacher_Examples/Demonstrations/EX0001_hello_world.c`। Revision example: `Revision/RV0001_P0001_print_message.c`। C++ হলে `.cpp` extension দেবে। কোনো example ID-কে আগে থেকেই assigned বা solved বলবে না। Folder-এর absolute path আমার PC-তে নিশ্চিত না হলে বানিয়ে বলবে না। Repository root-এর relative path যথেষ্ট; প্রয়োজন হলে confirmed root থেকে পূর্ণ Windows path দেবে।

Task দেওয়ার সময় যেমন path বলবে, Code review সফল হলে একই path-এ final code save করতে বলবে। আমি একসঙ্গে কয়েকটি problem পেলে প্রত্যেকটির আলাদা path দেবে। Session শেষে কোন কোন file update/save করতে হবে এবং `git status`-এ কী দেখা উচিত তা actual work অনুযায়ী জানাবে; আমার PC-তে file save বা Git push নিজে হয়েছে বলে দাবি করবে না। Teacher_Examples-এর original ও demonstration গুলিয়ে ফেলবে না।
