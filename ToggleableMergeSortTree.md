# 要素のON/OFF可能なMergeSortTree

$i$ 番目の要素が存在する/しないを切り替えることができる。

可換モノイドを乗せることができる。

- `ToggleableMergeSortTree::new(pairs)`: `pairs` （ `(key, value)` の組の `Vec` ）から構築する（初期状態ではどの要素も存在しない）
- `ToggleableMergeSortTree::with_state(pairs, states)`: `pairs` と初期状態を指定して構築する
- `set(&mut self, i, state)`: `i` 番目の要素の状態を `state` に変更する
- `prod(&self, index_range, value_range) -> M::S`: 位置と値の区間を指定し、モノイド積を得る
- `max_right(&self, l, key_range, predicate)`, `min_left(&self, r, key_range, predicate)`: 二分探索する（ACL セグメント木の `max_right`, `min_left` と同様の機能）

## コード

<details><summary>コードを展開</summary>
    
```rs
use ac_library::{Segtree, Monoid};

#[derive(Clone)]
/// 要素の ON/OFF 可能な MergeSortTree (位置の区間と値の区間を両方指定してモノイド積を得られるデータ構造)
/// 任意の $i$ について、 $i$ 番目の要素が存在する/しないを切り替えることができる
pub struct ToggleableMergeSortTree<K, M: Monoid> {
    len: usize,
    n: usize,
    pairs: Vec<(K, M::S)>,
    indices: Vec<Vec<u32>>,
    tree: Vec<Segtree<M>>,
    position: Vec<Vec<(u32, u32)>>,
}
impl<K: Clone + Ord, M: Monoid> ToggleableMergeSortTree<K, M> {
    /// 要素 `(key, value)` の Vec と初期状態 `states` を指定して構築する
    pub fn with_states(pairs: Vec<(K, M::S)>, states: &[bool]) -> Self {
        assert!(pairs.len() == states.len());
        let pairs = pairs.to_vec();
        let len = pairs.len();
        let n = len.next_power_of_two();
        let mut indices = vec![vec![]; 2 * n];
        for i in 0 .. pairs.len() {
            indices[n + i].push(i as u32);
        }
        for i in (1 .. n).rev() {
            let (dst, src) = indices.split_at_mut(i * 2);
            Self::merge(&pairs, &mut dst[i], &src[0], &src[1]);
        }
        let mut position = vec![vec![]; len];
        for a in 0 .. 2 * n {
            for j in 0 .. indices[a].len() {
                position[indices[a][j] as usize].push((a as u32, j as u32));
            }
        }
        let tree = (0 .. 2 * n).map(|i| {
            let v = indices[i].iter().map(|&j| {
                if states[j as usize] {
                    pairs[j as usize].1.clone()
                } else {
                    M::identity()
                }
            }).collect::<Vec<_>>();
            Segtree::<M>::from(v)
        }).collect::<Vec<_>>();
        Self { len, n, pairs, position, indices, tree }
    }

    /// `pairs` から構築する（初期状態: すべて存在しない）
    pub fn new(pairs: Vec<(K, M::S)>) -> Self {
        let n = pairs.len();
        Self::with_states(pairs, &vec![false; n])
    }

    fn merge(pairs: &[(K, M::S)], dst: &mut Vec<u32>, src1: &[u32], src2: &[u32]) {
        dst.reserve_exact(src1.len() + src2.len());
        let mut i = 0;
        let mut j = 0;
        while i < src1.len() && j < src2.len() {
            if pairs[src1[i] as usize].0 <= pairs[src2[j] as usize].0 {
                dst.push(src1[i]);
                i += 1;
            } else {
                dst.push(src2[j]);
                j += 1;
            }
        }
        dst.extend_from_slice(&src1[i ..]);
        dst.extend_from_slice(&src2[j ..]);
    }

    /// `i` 番目の要素の状態を `state` にする
    pub fn set(&mut self, i: usize, state: bool) {
        assert!(i < self.len);
        if state {
            for &(a, j) in &self.position[i] {
                self.tree[a as usize].set(j as usize, self.pairs[i].1.clone());
            }
        } else {
            for &(a, j) in &self.position[i] {
                self.tree[a as usize].set(j as usize, M::identity());
            }
        }
    }

    fn prod_sub(&self, k: usize, key_range: &impl std::ops::RangeBounds<K>) -> M::S {
        use std::ops::Bound::*;
        let i0 = match key_range.start_bound() {
            Included(a) => self.indices[k].partition_point(|&i| &self.pairs[i as usize].0 < a ),
            Excluded(a) => self.indices[k].partition_point(|&i| &self.pairs[i as usize].0 <= a ),
            Unbounded => 0,
        };
        let i1 = match key_range.end_bound() {
            Included(a) => self.indices[k].partition_point(|&i| &self.pairs[i as usize].0 <= a ),
            Excluded(a) => self.indices[k].partition_point(|&i| &self.pairs[i as usize].0 < a ),
            Unbounded => self.indices[k].len(),
        };
        self.tree[k].prod(i0 .. i1)
    }

    /// 位置が `index_range` に含まれ、値が `key_range` に含まれる要素のモノイド積を得る
    pub fn prod(&self, index_range: impl std::ops::RangeBounds<usize>, key_range: impl std::ops::RangeBounds<K>) -> M::S {
        use std::ops::Bound::*;
        let mut l = match index_range.start_bound() { Included(&l) => l, Excluded(&r) => r + 1, Unbounded => 0 };
        let mut r = match index_range.end_bound() { Included(&r) => r.saturating_sub(1), Excluded(&r) => r, Unbounded => self.len };
        assert!(r <= self.len);
        l += self.n;
        r += self.n;
        let mut prod_l = M::identity();
        let mut prod_r = M::identity();
        while l < r {
            if l & 1 != 0 {
                prod_l = M::binary_operation(&prod_l, &self.prod_sub(l, &key_range));
                l += 1;
            }
            l >>= 1;
            if r & 1 != 0 {
                r -= 1;
                prod_r = M::binary_operation(&self.prod_sub(r, &key_range), &prod_r);
            }
            r >>= 1;
        }
        M::binary_operation(&prod_l, &prod_r)
    }

    /// 位置が `l..r` に含まれ、値が `key_range` に含まれる要素のモノイド積が `predicate` を満たすような最大の `r` を得る
    pub fn max_right(&self, mut l: usize, key_range: impl std::ops::RangeBounds<K>, mut predicate: impl FnMut(&M::S) -> bool) -> usize {
        assert!(l <= self.len);
        assert!(predicate(&M::identity()));
        if l == self.len { return self.len; }
        l += self.n;
        let mut x = M::identity();
        loop {
            l >>= l.trailing_zeros();
            let y = M::binary_operation(&x, &self.prod_sub(l, &key_range));
            if !predicate(&y) {
                while l < self.n {
                    l *= 2;
                    let y = M::binary_operation(&x, &self.prod_sub(l, &key_range));
                    if predicate(&y) {
                        x = y;
                        l += 1;
                    }
                }
                return l - self.n;
            }
            x = y;
            l += 1;
            if l.is_power_of_two() {
                break;
            }
        }
        self.len
    }

    /// 位置が `l..r` に含まれ、値が `key_range` に含まれる要素のモノイド積が `predicate` を満たすような最小の `l` を得る
    pub fn min_left(&self, mut r: usize, value_range: impl std::ops::RangeBounds<K>, mut predicate: impl FnMut(&M::S) -> bool) -> usize {
        assert!(r <= self.len);
        assert!(predicate(&M::identity()));
        if r == 0 { return 0; }
        r += self.n;
        let mut x = M::identity();
        loop {
            r -= 1;
            r >>= r.trailing_ones();
            let y = M::binary_operation(&self.prod_sub(r, &value_range), &x);
            if !predicate(&y) {
                while r < self.n {
                    r = 2 * r + 1;
                    let y = M::binary_operation(&self.prod_sub(r, &value_range), &x);
                    if predicate(&y) {
                        x = y;
                        r -= 1;
                    }
                }
                return r + 1 - self.n;
            }
            x = y;
            if r.is_power_of_two() {
                break;
            }
        }
        0
    }
}

```

</details>

## 群ver
群にすることで Fenwick Tree 構造が使えるようになり 2 倍くらい高速化できる。
以下のトレイトを実装する必要がある。

```rust
pub trait Group: Monoid {
  fn inverse(x: &<Self as Monoid>::S) -> <Self as Monoid>::S;
}
```

### コード
<details><summary>コードを展開</summary>

```rust
pub mod toggleable_mergesorttree_group {
    use ac_library::Monoid;
    use std::ops::Bound::*;

    pub trait Group: Monoid {
        fn inverse(x: &<Self as Monoid>::S) -> <Self as Monoid>::S;
    }

    #[derive(Clone)]
    /// 要素の ON/OFF 可能な MergeSortTree (位置の区間と値の区間を両方指定してモノイド積を得られるデータ構造)
    /// 逆演算を要求することで log を一つ落とした
    /// 任意の $i$ について、 $i$ 番目の要素が存在する/しないを切り替えることができる
    pub struct ToggleableGroupMergeSortTree<K, G: Group> {
        len: usize,
        pairs: Vec<(K, G::S)>,
        indices: Vec<Vec<u32>>,
        states: Vec<bool>,
        tree: Vec<Vec<G::S>>,
        position: Vec<Vec<(u32, u32)>>,
    }
    impl<K: Clone + Ord, G: Group> ToggleableGroupMergeSortTree<K, G> {

        /// 要素 `(key, value)` の Vec と初期状態 `states` を指定して構築する
        pub fn with_states(pairs: Vec<(K, G::S)>, states: Vec<bool>) -> Self {
            assert!(pairs.len() == states.len());
            let len = pairs.len();
            
            let mut indices = Vec::with_capacity(len + 1);
            indices.push(vec![]);
            for i in 0 .. len as u32 {
                indices.push(vec![i]);
            }
            for i in 1 ..= len {
                let j = i + lsb(i);
                if j <= len {
                    let (front, back) = indices.split_at_mut(j);
                    Self::merge(&pairs, &mut back[0], &front[i]);
                }
            }

            let mut position = vec![vec![]; len];
            for i in 1 ..= len {
                for (j, &k) in indices[i].iter().enumerate() {
                    position[k as usize].push((i as u32, j as u32));
                }
            }

            let tree = indices.iter().map(|indices| {
                let mut tree = vec![G::identity(); indices.len() + 1];
                for (i, &j) in indices.iter().enumerate() {
                    if states[j as usize] {
                        tree[i + 1] = pairs[j as usize].1.clone();
                    }
                }
                for i in 1 ..= indices.len() {
                    let j = i + lsb(i);
                    if j <= indices.len() {
                        tree[j] = G::binary_operation(&tree[j], &tree[i]);
                    }
                }
                tree
            }).collect::<Vec<_>>();

            Self { len, pairs, states, position, indices, tree }
        }

        /// `pairs` から構築する（初期状態: すべて存在しない）
        pub fn new(pairs: Vec<(K, G::S)>) -> Self {
            let states = vec![false; pairs.len()];
            Self::with_states(pairs, states)
        }

        fn merge(pairs: &[(K, G::S)], dst: &mut Vec<u32>, src1: &[u32]) {
            let src2 = std::mem::replace(dst, Vec::with_capacity(dst.len() + src1.len()));
            let mut i = 0;
            let mut j = 0;
            while i < src1.len() && j < src2.len() {
                if pairs[src1[i] as usize].0 <= pairs[src2[j] as usize].0 {
                    dst.push(src1[i]);
                    i += 1;
                } else {
                    dst.push(src2[j]);
                    j += 1;
                }
            }
            dst.extend_from_slice(&src1[i ..]);
            dst.extend_from_slice(&src2[j ..]);
        }

        /// `i` 番目の要素の状態を `state` にする
        pub fn set(&mut self, i: usize, state: bool) {
            assert!(i < self.len);

            if self.states[i] == state {
                return;
            }
            self.states[i] = state;
            
            let add = if state { self.pairs[i].1.clone() } else { G::inverse(&self.pairs[i].1) };

            for &(t, p) in &self.position[i] {
                let tree = &mut self.tree[t as usize];
                let mut p = p as usize + 1;
                while p < tree.len() {
                    tree[p] = G::binary_operation(&tree[p], &add);
                    p += lsb(p);
                }
            }
        }

        fn prod_sub(&self, k: usize, key_range: &impl std::ops::RangeBounds<K>) -> G::S {
            let tree = &self.tree[k];

            let mut i1 = match key_range.end_bound() {
                Included(a) => self.indices[k].partition_point(|&i| &self.pairs[i as usize].0 <= a ),
                Excluded(a) => self.indices[k].partition_point(|&i| &self.pairs[i as usize].0 < a ),
                Unbounded => self.indices[k].len(),
            };
            let mut prod = G::identity();
            {
                while i1 != 0 {
                    prod = G::binary_operation(&tree[i1], &prod);
                    i1 -= lsb(i1);
                }
            }

            let i0 = match key_range.start_bound() {
                Included(a) => Some(self.indices[k].partition_point(|&i| &self.pairs[i as usize].0 < a )),
                Excluded(a) => Some(self.indices[k].partition_point(|&i| &self.pairs[i as usize].0 <= a )),
                Unbounded => None,
            };
            if let Some(mut i0) = i0 {
                let mut sub = G::identity();
                while i0 != 0 {
                    sub = G::binary_operation(&tree[i0], &sub);
                    i0 -= lsb(i0);
                }
                prod = G::binary_operation(&G::inverse(&sub), &prod);
            }

            prod
        }

        fn prod_prefix(&self, mut r: usize, key_range: &impl std::ops::RangeBounds<K>) -> G::S {
            assert!(r <= self.len);

            let mut prod = G::identity();
            while r != 0 {
                prod = G::binary_operation(&prod, &self.prod_sub(r, key_range));
                r -= lsb(r);
            }
            prod
        }

        /// 位置が `index_range` に含まれ、値が `value_range` に含まれる要素のモノイド積を得る
        pub fn prod(&self, index_range: impl std::ops::RangeBounds<usize>, key_range: impl std::ops::RangeBounds<K>) -> G::S {
            let r = match index_range.end_bound() { Included(&r) => r.saturating_sub(1), Excluded(&r) => r, Unbounded => self.len };
            assert!(r <= self.len);
            let mut prod = self.prod_prefix(r, &key_range);
            let l = match index_range.start_bound() { Included(&l) => Some(l), Excluded(&r) => Some(r + 1), Unbounded => None };
            if let Some(l) = l {
                let inv = G::inverse(&self.prod_prefix(l, &key_range));
                prod = G::binary_operation(&inv, &prod);
            }
            prod
        }

        pub fn max_right(&self, l: usize, key_range: impl std::ops::RangeBounds<K> + Clone, mut predicate: impl FnMut(&G::S) -> bool) -> usize {
            let mut d = self.tree.len().next_power_of_two() / 2;
            let mut r = 0;
            let mut x = G::inverse(&self.prod(.. l, key_range.clone()));
            while d != 0 {
                if d + r < self.tree.len() {
                    let y = G::binary_operation(&x, &self.prod_sub(d + r, &key_range));
                    if d + r <= l || predicate(&y) {
                        x = y;
                        r += d;
                    }
                }
                d /= 2;
            }
            r
        }
    }

    #[inline]
    fn lsb(i: usize) -> usize {
        i & i.wrapping_neg()
    }
}
pub use toggleable_mergesorttree_group::ToggleableGroupMergeSortTree;

```
    
</details>
