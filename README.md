# Hızlı Ruby

**English** · [Türkçe](README.tr.md)

Short Ruby lesson notes in Turkish: installation, variables, input and output, strings and numbers.

> **Status:** Archived. Tutorial from 2015, kept for reference; no longer maintained.

> **Language:** The lessons are written in Turkish; only this README is in English.

I wrote these notes in March 2015 while I was learning Ruby myself, as a quick ("hızlı") Turkish
introduction for beginners. Each lesson explains a topic with short examples and their output. The
series stops after the fifth lesson.

## Lessons
1. [Installation](01_Kurulum.md) — RubyInstaller on Windows, `apt-get` on Linux, checking with `ruby -v`
2. [Variables and comments](02_Deyiskenler_ve_Yorum_Satiri.md) — comments, naming rules, parallel assignment, local, global, class and instance variables, constants, symbols
3. [Basic input and output](03_Temel_Girdi_ve_Cikti_Islemleri.md) — `puts`, `print`, `gets`, `inspect`, `chop`, `chomp`
4. [Strings](04_Metinler.md) — `String.new`, quotes and interpolation, `%Q` / `%q`, heredocs, escape characters, `length`, `count`, concatenation, case methods, `strip`, `to_s`, `split` / `join`
5. [Numbers](05_Sayilar.md) — the `Numeric` class hierarchy, `Fixnum` / `Bignum`, octal, binary and hexadecimal literals, `Float`, `Complex`, `Rational`, `BigDecimal`

> Written for Ruby 2.2 on Windows in 2015. Some details are outdated: `Fixnum` and `Bignum` were
> merged into `Integer` in Ruby 2.4, and `BigDecimal.new` has been removed (use `BigDecimal("0.5")`).
> A few example outputs in the strings lesson are also wrong.

## Related projects
- [rails_starter_kit](https://github.com/furkancelik/rails_starter_kit) — the Rails scaffold app I built the same week
- [Sinatra-MVC](https://github.com/furkancelik/Sinatra-MVC) — the Sinatra MVC skeleton I put together later that month
