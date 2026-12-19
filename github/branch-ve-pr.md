# GitHub'da Dallanma ve Pull Request İş Akışı

## Nerede karşılaştım?
Bir depoda yeni bir not veya özellik eklerken değişiklikleri doğrudan ana dala göndermeden izole tutmaya çalışırken karşılaştım.

## Ne öğrendim?
Ayrı bir dal açmak ana dalın kararlı kalmasını sağlar; Pull Request ise yapılan commit'lerin incelenip birleştirilmesini ve `Closes #1` ifadesiyle ilgili issue'nun otomatik kapatılmasını sağlar.

## Örnek
```text
main (kararlı temel)
  └── github-branch-pr-akisi
        ├── commit 1: github/branch-ve-pr.md eklenir
        └── commit 2: README.md tablosuna satır eklenir
              └── PR açılır (Closes #1) -> Merge -> Dal silinir
