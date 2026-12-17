 # Dạng 1: Arrays & Hashing (2 tuần)

## Ngày 1 - Lý thuyết
Không giải bài hôm nay. Đọc, chép lại template bằng tay, tự cài lại từ đầu, xem 1–2 video/bài giảng về dạng này.

### Ý chính
- Dùng Map/Set để tra cứu O(1) thay vì lồng 2 vòng for O(n²).
- Nhận biết: cần đếm tần suất, tìm trùng, tìm cặp bù (target - x), gom nhóm theo 'chữ ký' (key).
- Prefix/suffix array: tính sẵn để trả lời truy vấn O(1).

### Template (TypeScript)
```ts
const seen = new Map<number, number>();
for (let i = 0; i < nums.length; i++) {
  const need = target - nums[i];
  if (seen.has(need)) return [seen.get(need)!, i];
  seen.set(nums[i], i);
}
```

### Checklist ngày 1
- [ ] Đọc lý thuyết + hiểu vì sao dạng này giảm độ phức tạp
- [ ] Viết lại template không nhìn
- [ ] Ghi 3 "dấu hiệu nhận biết" bằng lời của mình:
  1.
  2.
  3.

## Ngày 2–13 - Luyện tập (2 bài/ngày, dễ → khó)
Mỗi ngày 2 bài (khoảng 60–90 phút). Mỗi bài: tự nghĩ 25–30 phút → bí thì xem gợi ý → **tự code lại không nhìn** → ghi lại bài học. Lưu code vào `solutions/`. Nếu còn sức, làm thêm bài cùng dạng trên LeetCode.

| Ngày | Xong | # | Bài | File | Độ khó | Thời gian | Ghi chú / bài học |
|---|---|---|---|---|---|---|---|
| Ngày 2 | [x] | 217 | [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) | [217-contains-duplicate.ts](../solutions/01-arrays-hashing/217-contains-duplicate.ts) | Easy | | Map/Set tra cứu O(1), gặp lại thì return true. Time O(n), Space O(n) |
| Ngày 2 | [x] | 169 | [Majority Element](https://leetcode.com/problems/majority-element/) | [169-majority-element.ts](../solutions/01-arrays-hashing/169-majority-element.ts) | Easy | | Đếm tần suất bằng Map, O(n)/O(n). Cách 2: Boyer-Moore voting O(1) bộ nhớ |
| Ngày 3 | [x] | 242 | [Valid Anagram](https://leetcode.com/problems/valid-anagram/) | [242-valid-anagram.ts](../solutions/01-arrays-hashing/242-valid-anagram.ts) | Easy | | Đếm ký tự s rồi trừ theo t. Cần cải thiện: check độ dài trước, thoát sớm khi đếm âm, follow-up Unicode dùng `for...of` |
| Ngày 3 | [x] | 448 | [Find All Numbers Disappeared in an Array](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/) | [448-find-all-numbers-disappeared-in-an-array.ts](../solutions/01-arrays-hashing/448-find-all-numbers-disappeared-in-an-array.ts) | Easy | | Set rồi duyệt 1..n, O(n)/O(n). Follow-up O(1): đánh dấu âm tại index trên chính `nums` |
| Ngày 4 | [x] | 1 | [Two Sum](https://leetcode.com/problems/two-sum/) | [1-two-sum.ts](../solutions/01-arrays-hashing/1-two-sum.ts) | Easy | | Map số -> index; kiểm tra số bù `target - x` TRƯỚC rồi mới `set`. Time O(n), Space O(n). `map.has` không thu hẹp kiểu của `map.get` nên cần `!` hoặc gán biến rồi check `!== undefined` |
| Ngày 4 | [x] | 387 | [First Unique Character in a String](https://leetcode.com/problems/first-unique-character-in-a-string/) | [387-first-unique-character-in-a-string.ts](../solutions/01-arrays-hashing/387-first-unique-character-in-a-string.ts) | Easy | | Đếm tần suất (Map hoặc mảng 26 ô), rồi duyệt lại `s` theo index để giữ thứ tự, gặp đếm = 1 thì trả index, không có trả -1. Time O(n), Space O(1) (tối đa 26 ký tự). `charCodeAt(i) - 97` đổi chữ thường thành ô 0..25 |
| Ngày 5 | [x] | 49 | [Group Anagrams](https://leetcode.com/problems/group-anagrams/) | [49-group-anagrams.ts](../solutions/01-arrays-hashing/49-group-anagrams.ts) | Medium | | Key = chữ cái sắp xếp (`split/sort/join`) rồi gom vào `Map<key, string[]>`, trả `Array.from(map.values())`. Time O(n·k log k), Space O(n·k). Cách 2: key là mảng đếm 26 ô `join(",")` -> O(n·k) |
| Ngày 5 | [x] | 383 | [Ransom Note](https://leetcode.com/problems/ransom-note/) | [383-ransom-note.ts](../solutions/01-arrays-hashing/383-ransom-note.ts) | Easy | | Đếm `magazine` vào Map, duyệt `ransomNote` trừ dần, thiếu chữ (không có hoặc đã về 0) thì return false. Time O(n+m), Space O(1). Khác 242: magazine được dư chữ, chỉ không được thiếu |
| Ngày 6 | [x] | 347 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | [347-top-k-frequent-elements.ts](../solutions/01-arrays-hashing/347-top-k-frequent-elements.ts) | Medium | |  Đếm tần suất bằng Map. Cách 1: sort theo tần suất, O(n log n). Cách 2: bucket sort (mảng `n+1` ô, ô `c` chứa các số xuất hiện `c` lần), duyệt từ ô lớn nhất xuống đến khi đủ `k`, Time O(n), Space O(n). `Array.from({length: n+1}, () => [])` để mỗi ô là mảng riêng (không dùng `fill([])`) |
| Ngày 6 | [x] | 205 | [Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/) | [205-isomorphic-strings.ts](../solutions/01-arrays-hashing/205-isomorphic-strings.ts) | Easy | |  Cách 1: Map lưu index xuất hiện đầu tiên của `s[i]` và `t[i]`, hai index phải bằng nhau. Cách 2: hai Map `s->t` và `t->s`, kiểm tra cả hai chiều (1-1). Time O(n), Space O(k) |
| Ngày 7 | [x] | 238 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | [238-product-of-array-except-self.ts](../solutions/01-arrays-hashing/238-product-of-array-except-self.ts) | Medium | |  Tích bên trái × tích bên phải của mỗi vị trí, không dùng phép chia. Cách 1: mảng `left`, `right`, 3 vòng, O(n)/O(n). Cách 2: ghi tích trái vào `answer`, tích phải dùng 1 biến chạy từ phải sang (nhân trước rồi mới cập nhật), Space O(1) không tính `answer` |
| Ngày 7 | [x] | 290 | [Word Pattern](https://leetcode.com/problems/word-pattern/) | [290-word-pattern.ts](../solutions/01-arrays-hashing/290-word-pattern.ts) | Easy | |  Giống 205 nhưng một vế là chữ của `pattern`, vế kia là từ của `s.split(" ")`. Kiểm tra độ dài `pattern.length === words.length` trước. Hai Map lưu index xuất hiện đầu tiên (hoặc hai Map 2 chiều). Time O(n), Space O(n). Lỗi hay gặp: `set` nhầm Map, dùng `s.charAt(i)` thay vì `pattern[i]` |
| Ngày 8 | [x] | 36 | [Valid Sudoku](https://leetcode.com/problems/valid-sudoku/) | [36-valid-sudoku.ts](../solutions/01-arrays-hashing/36-valid-sudoku.ts) | Medium | |  Ba mảng 9 Set (`rows`, `cols`, `boxes`) tạo bằng `Array.from({length: 9}, () => new Set())` (không dùng `fill`), duyệt 81 ô một lần, bỏ qua `.`, gặp trùng trong hàng/cột/khối thì false. Chỉ số khối `b = floor(r/3)*3 + floor(c/3)`. Time O(1), Space O(1) (tổng quát O(n²)) |
| Ngày 8 | [x] | 454 | [4Sum II](https://leetcode.com/problems/4sum-ii/) | [454-4sum-ii.ts](../solutions/01-arrays-hashing/454-4sum-ii.ts) | Medium | |  Chia đôi: Map đếm số lần của mọi tổng `nums1[i]+nums2[j]`, rồi với mỗi `nums3[k]+nums4[l]` cộng `map.get(-sum) ?? 0` vào kết quả. Value là SỐ LẦN (không phải index) vì đề hỏi số bộ. Bước 2 chỉ đọc Map, không trừ. Time O(n²), Space O(n²) thay vì O(n⁴) |
| Ngày 9 | [x] | 128 | [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | [128-longest-consecutive-sequence.ts](../solutions/01-arrays-hashing/128-longest-consecutive-sequence.ts) | Medium | |  Bỏ mọi số vào Set; chỉ bắt đầu đếm từ số `x` mà `x-1` không có trong Set, rồi đi tiếp `x+1, x+2...` bằng `while`; `length` bắt đầu từ 1, `best` giữ max. Mỗi số chỉ được đi qua 1 lần nên O(n) (không sort O(n log n)). Time O(n), Space O(n) |
| Ngày 9 | [ ] | 525 | [Contiguous Array](https://leetcode.com/problems/contiguous-array/) | [525-contiguous-array.ts](../solutions/01-arrays-hashing/525-contiguous-array.ts) | Medium | | |
| Ngày 10 | [ ] | 271 | [Encode and Decode Strings](https://leetcode.com/problems/encode-and-decode-strings/) | [271-encode-and-decode-strings.ts](../solutions/01-arrays-hashing/271-encode-and-decode-strings.ts) | Medium | | |
| Ngày 10 | [ ] | 189 | [Rotate Array](https://leetcode.com/problems/rotate-array/) | [189-rotate-array.ts](../solutions/01-arrays-hashing/189-rotate-array.ts) | Medium | | |
| Ngày 11 | [ ] | 560 | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | [560-subarray-sum-equals-k.ts](../solutions/01-arrays-hashing/560-subarray-sum-equals-k.ts) | Medium | | |
| Ngày 11 | [ ] | 48 | [Rotate Image](https://leetcode.com/problems/rotate-image/) | [48-rotate-image.ts](../solutions/01-arrays-hashing/48-rotate-image.ts) | Medium | | |
| Ngày 12 | [ ] | 73 | [Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/) | [73-set-matrix-zeroes.ts](../solutions/01-arrays-hashing/73-set-matrix-zeroes.ts) | Medium | | |
| Ngày 12 | [ ] | 54 | [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) | [54-spiral-matrix.ts](../solutions/01-arrays-hashing/54-spiral-matrix.ts) | Medium | | |
| Ngày 13 | [ ] | 41 | [First Missing Positive](https://leetcode.com/problems/first-missing-positive/) | [41-first-missing-positive.ts](../solutions/01-arrays-hashing/41-first-missing-positive.ts) | Hard | | |
| Ngày 13 | [ ] | 974 | [Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/) | [974-subarray-sums-divisible-by-k.ts](../solutions/01-arrays-hashing/974-subarray-sums-divisible-by-k.ts) | Medium | | |

## Ngày 14 - Ôn tập & mock
- [ ] Làm lại các bài không tự giải được (đánh dấu ở bảng trên)
- [ ] 1 bài Medium chưa gặp cùng dạng, bấm giờ 30–40 phút, vừa code vừa nói to như phỏng vấn
- [ ] Tổng kết: dấu hiệu nhận biết, lỗi hay mắc, biến thể cần nhớ:
