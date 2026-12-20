# Лаб 15: Git workflow, PR review ба CI

- Нэр: Г. Тэмүүжин
- Оюутны код: B232270020
- GitHub: [TemuujinMUST](https://github.com/TemuujinMUST)
- Репо: https://github.com/TemuujinMUST/lab15-sqat
- Хувилбар: **ганцаараа** (Хэсэг 3-ын нөөц хувилбар, хамтрагчгүй)

## java -version, mvn -version (`results/versions.txt`)

```
java version "17" 2021-09-14 LTS
Java(TM) SE Runtime Environment (build 17+35-LTS-2724)
Java HotSpot(TM) 64-Bit Server VM (build 17+35-LTS-2724, mixed mode, sharing)
Apache Maven 3.9.10 (5f519b97e944483d878815739f519b2eade0a91d)
Maven home: /opt/homebrew/Cellar/maven/3.9.10/libexec
Java version: 17, vendor: Oracle Corporation, runtime: /Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8
OS name: "mac os x", version: "26.6", arch: "aarch64", family: "mac"
```

Локал орчин нь Oracle JDK 17 (macOS). CI нь `actions/setup-java@v6`-аар Temurin 17 ашигладаг. Хоёулаа Java 17 тул үр дүн ижил гарсан.

### Эхлэлийн шалгалт (`results/mvn-verify-start.txt`)

| Хаалга | Үр дүн |
|---|---|
| Checkstyle | `You have 0 Checkstyle violations.` |
| Surefire | `Tests run: 4, Failures: 0, Errors: 0, Skipped: 0` |
| JaCoCo | `All coverage checks have been met.` |
| Нийт | `BUILD SUCCESS` |

---

## Төсөл ба CI-ийн хаалганууд

Maven төсөл: энгийн тооны машин (`Calculator`) + гурван хаалгатай CI (`.github/workflows/ci.yml`, job нэр `build`, команд `mvn -B verify`).

| # | Хаалга | Maven үе шат | Улаан болох нөхцөл |
|---|---|---|---|
| 1 | Checkstyle (`checkstyle.xml`, тестийн код орно) | `validate` | Нэг ч зөрчил |
| 2 | Surefire (JUnit 5) | `test` | Нэг ч тест унах |
| 3 | JaCoCo `check` | `verify` | Шугамын хамралт < 80% |

---

## Хэсэг 1: Репо + хамгаалагдсан main

### Ruleset-ийн тохиргоо

Settings → Rules → Rulesets → **Main branch ruleset** (GitHub API-аас шалгасан утгууд):

| Тохиргоо | Утга |
|---|---|
| Enforcement | **Active** |
| Target | Default branch (`main`) |
| Require a pull request before merging | ✓, Required approvals: **0** (ганцаараа: GitHub авторыг өөрийн PR-ыг approve хийлгэдэггүй) |
| Require status checks to pass | ✓, шаардлагатай check: **`build`** (GitHub Actions) |
| Require branches to be up to date before merging | ✓ (`strict_required_status_checks_policy: true`) |
| Block force pushes | ✓ (`non_fast_forward`) |
| Restrict deletions | ✓ (`main`-ийг устгах боломжгүй) |
| Bypass list | **Хоосон** |

### Шууд push-ийн шалгалт (`results/direct-push-rejected.txt`)

`main` дээр шууд commit хийж push хийхэд GitHub татгалзсан:

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
error: failed to push some refs to 'https://github.com/TemuujinMUST/lab15-sqat.git'
```

Ruleset-ийн хоёр дүрэм хоёулаа ажилласан: PR-гүй өөрчлөлт болон `build` check-гүй commit. Дараа нь `git reset --hard origin/main`-аар локал commit-ийг буцаасан. Хэсэг 1-ийн `results/` файлууд PR #1-ээр орсон.

---

## Хэсэг 2–3: PR #1, multiply ба divide

**PR #1:** https://github.com/TemuujinMUST/lab15-sqat/pull/1 (squash merge → `d5eb8e4`)

| Commit | Агуулга | CI (`build`) | Локал нотолгоо |
|---|---|---|---|
| `76c6830` | `multiply`, `divide` (b == 0 → `IllegalArgumentException`) + 7 тест | ✅ success | `results/mvn-verify-pr1.txt`: 0 violations, **Tests run: 11**, coverage met |
| `e6b62f0` | Review-ийн засвар: `divide`-ийн Javadoc, хилийн 3 assert + `divideZeroDividend` тест, `review-ai.md` | ✅ success | `results/mvn-verify-pr1-review.txt`: 0 violations, **Tests run: 12**, coverage met |

PR-ын тайлбар нь «Юу өөрчилсөн / Яагаад / Хэрхэн тестэлсэн» гэсэн гурван хэсэгтэй. Тестүүд нь multiply-д эерэг, 0, сөрөг, divide-д энгийн, таслагдах хуваалт (`divide(-7, 2) == -3`, `divide(7, -2) == -3`, `divide(-7, -2) == 3`), хуваагч ±1, хуваагдагч 0, `assertThrows`-оор 0-д хуваах (алдааны мессежийг ч шалгасан) тохиолдлыг хамарна.

### Review: ганцаараа хувилбар

Review-ийг `review-checklist.md`-ийн 6 чиглэлээр, AI туслахын (Claude Opus 5.5, Claude Code) тусламжтай хийсэн. AI-д PR-ын diff-ийг (`git diff main...feature/multiply-divide`) өгч review хийлгэсэн. Гаралтыг нь [review-ai.md](review-ai.md)-д хадгалсан. Олдвор бүрийг PR-ын тухайн мөрөн дээр (Files changed → мөр → Start a review) inline сэтгэгдэл болгон бичиж, олдвор бүрд авторын хувиар хариулсан (7 сэтгэгдэл, 7 хариулт). Бүх сэтгэгдэл `76c6830` commit-ийн мөрөнд бичигдсэн тул засварын дараа зассан хэсгүүд нь «Outdated» болж харагдана.

### Review-ийн олдворуудын хүснэгт

| # | Олдвор (файл:мөр) | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|---|
| 1 | `Calculator.java:23`: `multiply(Integer.MAX_VALUE, 2)` нь `-2` буцаана, overflow чимээгүй буруу хариу өгнө | 1. Зөв байдал (хамгийн их/бага утга) | **Няцаасан.** `add`/`subtract` ч int-ийн overflow дээр адил эргэдэг, Java-гийн `*` операторын semantics-тэй нийцтэй. Зөвхөн `multiply`-г `multiplyExact` болговол класс доторх зан төлөв зөрнө. Overflow-ийн бодлогыг 4 методод тусдаа PR-аар шийднэ |
| 2 | `Calculator.java:31`: `divide(Integer.MIN_VALUE, -1)` нь `Integer.MIN_VALUE` буцаана, BVA-д тестгүй | 1. Зөв байдал (хамгийн их/бага утга) | **Няцаасан.** #1-тэй ижил шалтгаан (int-ийн overflow бодлого) |
| 3 | `Calculator.java:26`: Javadoc нь 0 руу таслах дүрэм болон `b == 0` үеийн exception-ийг хэлэхгүй | 3. Уншигдах байдал | **Зассан** (`e6b62f0`): таслах дүрэм, жишээ, `@throws IllegalArgumentException` нэмсэн |
| 4 | `CalculatorTest.java:67`: хуваагч сөрөг (`divide(7, -2)`), хоёулаа сөрөг, хуваагдагч 0 тестгүй | 2. Тестүүд / 1. Зөв байдал (BVA) | **Зассан** (`e6b62f0`): 2 assert болон `divideZeroDividend` тест нэмсэн |
| 5 | `Calculator.java:29`: Java 0-д хуваахад `ArithmeticException` шиддэг, `IllegalArgumentException` нь стандартаас өөр | 5. Дизайн | **Няцаасан.** Starter-ийн TODO болон лабын заавар `IllegalArgumentException`-ийг шууд заасан. `b` нь буруу аргумент тул утгын хувьд ч зөв |
| 6 | `Calculator.java:22`: төлөвгүй класс тул методуудыг `static` болгож болно | 5. Дизайн | **Няцаасан.** `add`/`subtract` instance метод. Зөвхөн шинэ методыг `static` болговол API нийцгүй болно, PR-ын хүрээнээс гадуур |
| 7 | `CalculatorTest.java:47`: нэг тестэд хоёр `assertEquals`, эхнийх нь унавал хоёр дахь нь ажиллахгүй | 2. Тестүүд | **Няцаасан.** Тест бүр нэг ойлголт шалгаж, `@DisplayName` нь тайлбарласан. `@ParameterizedTest` нэмэлт хамаарал шаардана |

**Дүн:** 7 олдвороос 2 нь зассан, 5 нь няцаасан. Няцаасан 5-ын 2 нь (#1, #2) бодит асуудал боловч PR-ын хүрээнээс гадуур тул хойшлуулсан. 2 нь (#5, #6) шаардлага, одоо байгаа API-г мэдэхгүйгээс үүдсэн худал дохио (2/7 ≈ 29%, Лекц 15-ын ~25%-тай ойролцоо). Checklist-ийн 4. Аюулгүй байдал ба 6. Процесс чиглэлд олдвор гараагүй.

Засварын дараа CI ногоон (`e6b62f0` → `build` success) болсны дараа PR #1-ийг **Squash and merge** хийсэн.

---

## Хэсэг 4: PR #2, улаан CI-ийг зориуд үзэх

**PR #2:** https://github.com/TemuujinMUST/lab15-sqat/pull/2 (squash merge → `6ef1490`)

| # | Commit | Өөрчлөлт | CI (`build`) | Унасан хаалга | Локал нотолгоо |
|---|---|---|---|---|---|
| 1 | `1ad07f6` | Зориуд муу `Percent_Of`: буруу нэр, `{}`-гүй `if`, зайгүй оператор, тестгүй | ❌ failure | 1. Checkstyle | `results/pr2-1-checkstyle.txt` |
| 2 | `1dcb11d` | Зөвхөн хэв маягийн засвар: `percentOf`, `{}`, `a * 100.0 / b`. Тест нэмээгүй | ❌ failure | 3. JaCoCo | `results/pr2-2-coverage.txt` |
| 3 | `3d6ca03` | `percentOf`-д 4 тест (`b == 0` салаа орно) | ✅ success | — | `results/pr2-3-green.txt` |
| 4 | `b3c0bb7` | Self-review-ийн засвар: `percentOf`-д Javadoc | ✅ success | — | — |

PR-ын Checks таб дээр commit бүрийн үр дүн хадгалагдсан: улаан → улаан → ногоон → ногоон. Улаан байх үед merge товч түгжигдсэн.

### 1-р commit: Checkstyle-ийн зөрчлүүд (`results/pr2-1-checkstyle.txt`)

```
[INFO] --- checkstyle:3.3.1:check (checkstyle-check) @ lab15-review-ci ---
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[39,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[40,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[41,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[41,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[41,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[41,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[INFO] BUILD FAILURE
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations.
```

6 зөрчил: MethodName 1, NeedBraces 1, WhitespaceAround 4 (`*` ба `/` тус бүрийн өмнө, ард). Энэ логт `Tests run` мөр ч, JaCoCo-гийн мөр ч **байхгүй**.

### 2-р commit: JaCoCo-гийн хамралт (`results/pr2-2-coverage.txt`)

```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0
[INFO] --- jacoco:0.8.12:check (coverage-check) @ lab15-review-ci ---
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

Хэв маяг засагдаж, хуучин 12 тест бүгд ногоон. Гэхдээ `percentOf`-ийн тестгүй 3 мөр (`if`, `return 0`, `return a * 100.0 / b`) хамралтыг 0.70 болгож 3-р хаалга унасан.

### 3-р commit: ногоон (`results/pr2-3-green.txt`)

```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

### Яагаад эхний логт JaCoCo гараагүй вэ: Maven-ий lifecycle

Maven-ий default lifecycle нь үе шатуудыг тогтсон дарааллаар ажиллуулна: `validate → compile → test → package → verify`. `mvn verify` гэвэл `verify` хүртэлх бүх үе шат дарааллаар ажиллах ба аль нэг үе шатанд plugin-ий goal унавал Maven build-ийг тэр дор нь зогсооно. `pom.xml`-д Checkstyle-ийн `check` goal нь хамгийн эхний `validate` үе шатанд, JaCoCo-гийн `check` нь хамгийн сүүлийн `verify` үе шатанд холбогдсон. Тиймээс 1-р commit-д build `validate` дээр (0.771 сек) зогсож, compile, Surefire, JaCoCo огт эхлээгүй. Хамралтын асуудал байсан ч харагдаагүй. 2-р commit-д Checkstyle давсан тул build `verify` хүртэл явж, сая JaCoCo-гийн зөрчил илэрсэн. Иймээс хаалгууд нэг нэгээрээ харагддаг: нэг улаан хаалгыг засахад дараагийн хаалганы алдаа гарч ирж болно. Хурдан, хямд шалгалтыг эхэнд тавьсан нь буруу хэв маягтай кодыг тест ажиллуулахаас өмнө секундын дотор буцаана.

### PR #2-ын self-review

| # | Олдвор (файл:мөр) | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|---|
| 1 | `Calculator.java:41`: `divide(a, 0)` exception шиддэг атал `percentOf(a, 0)` нь `0` буцаана. Дуудагч «0%» ба «хуваагч 0»-ийг ялгаж чадахгүй | 5. Дизайн / 1. Зөв байдал | **Няцаасан.** Лабын даалгавар `b == 0` үед `0` буцаахыг яг заасан, `percentOfZeroDenominatorReturnsZero` тест үүнийг баталгаажуулна. Хоёр методын зөрүүг ирээдүйд тусдаа PR-аар нэгтгэнэ |
| 2 | `Calculator.java:39`: бусад методууд Javadoc-той атал `percentOf`-д байхгүй | 3. Уншигдах байдал | **Зассан** (`b3c0bb7`) |

---

## Дүгнэлт

Review нь CI огт барьж чадахгүй асуудлуудыг олсон: `multiply(Integer.MAX_VALUE, 2) == -2` overflow, `divide`-ийн Javadoc-д таслах дүрэм ба exception тайлбаргүй байсан, `percentOf` ба `divide` хоёр 0-д хуваахад өөр өөр зан төлөвтэй байсан. Хамгийн сонирхолтой нь PR #1-ийн тестүүд хамралтын хаалгыг давсан ч `divide(7, -2)`, `divide(0, 5)` зэрэг хилийн утгуудыг шалгаагүй байсныг review олсон. Өөрөөр хэлбэл хамралт өндөр байх нь тест хангалттай гэсэн үг биш. Эсрэгээрээ CI нь хүн нүдээр алгасах механик асуудлыг тогтвортой барьсан: PR #2-ын 6 Checkstyle зөрчлийг мөр, баганатай нь, тестгүй 3 мөрийг «0.70 < 0.80» гэсэн яг тоогоор гаргаж, merge товчийг түгжсэн. Review-ийн олдворыг хүлээн авах эсэхийг шийдэхэд контекст (шаардлага, одоо байгаа API) хэрэгтэй байсан бөгөөд AI review-ийн 7 олдворын 2 нь яг ийм контекстгүйгээс худал дохио болсон. Тиймээс эцсийн шийдвэрийг хүн гаргах нь чухал хэвээр байна. Лекц 15-ын «жижиг PR, түргэн эргэлт» зарчим батлагдсан: PR бүрийн кодын өөрчлөлт хэдэн арван мөр байсан тул diff-ийг бүтнээр нь уншиж олдвор бүрийг тодорхой мөрөнд холбож чадсан, хоёр PR хоёулаа нэг өдөр merge хийгдсэн (PR #1 11:16, PR #2 11:49 UTC). Энэ процессыг курсын төслүүддээ хэрэглэнэ: хамгаалагдсан `main`, ногоон CI-гүйгээр merge хийхгүй байх, PR бүрийн тайлбарт «юу/яагаад/хэрхэн тестэлсэн» бичих нь алдааг багийн бусад гишүүдэд хүрэхээс өмнө зогсооно.
