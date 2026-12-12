# 実行環境のライセンス通知 / Runtime license notices

Python 3.10.15とNumPy 1.26.2の該当実装に関する原文通知です。README.md / README_EN.mdに記載した対応ソースと通知に加えて、runtime-notices/を同伴してください。原著作者の条件を変更するものではありません。全体へ一律に別ライセンスを適用しません。

- CPython 3.10.15: PSFおよび関連ライセンス、_randomのMT19937著作権・条件・免責。固定版Doc/license.rstも原文で収録し、そこに記載された各条件は該当する実装に適用されます。Python 3.13向けHACL*通知を転用していません。
- NumPy 1.26.2: NumPy本体・同梱成分、random/MT19937-Randomkit/PCG64/Philox/SFC64/distributions、masked arrays (numpy.ma)、Dragon4、PocketFFT。PocketFFTのsin/cos近似への帰属は共有近似部分への予防的帰属であり、NumPy全体を別条件とするものではありません。
- 対応する原文はruntime-notices/、版・公式取得元・SHAはADDITIONAL_COMPONENTS.tsv、全収録ファイルはALL_FILES_SHA256SUMS.txtを参照してください。もとのSHA256SUMS.txtは従来の14ファイル集合の検証用として保持しています。

These are original notices for the applicable components of Python 3.10.15 and NumPy 1.26.2. Accompany the sources/notices described in README.md and README_EN.md with runtime-notices/. Upstream rights, disclaimers and per-component conditions remain effective; there is no blanket replacement license. The original CPython Doc/license.rst is included as a version-specific record; its individual sections apply to the corresponding implementations. Python 3.13 HACL* notices have not been transferred. PocketFFT attribution is precautionary and limited to the shared sin/cos approximation kernel. See ADDITIONAL_COMPONENTS.tsv for official origins and hashes, and ALL_FILES_SHA256SUMS.txt for the expanded package inventory.
