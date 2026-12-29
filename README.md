Last updated: 2026-12-04

# مكتبة mutmut للغة APL

مكتبة mutmut للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `mutmut`.

## التثبيت

```
عمار مكتبة تحميل mutmut
```

أو من داخل مشروعك:

```apl
استورد mutmut
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `mutmut`، فلازم تكون متسطبة:

```
pip install mutmut
```

## الكلمات اللي بتضيفها

**215 عنصراً عربياً** (الدوال: 197، الثوابت: 18).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ميوتميوت_إحصاءات_برينت_إحصاءات` | `mutmut.stats.print_stats` | دالة |
| `ميوتميوت_إحصاءات_حالة` | `mutmut.stats.Stat` | دالة |
| `ميوتميوت_إحصاءات_حمّل_إحصاءات` | `mutmut.stats.load_stats` | دالة |
| `ميوتميوت_إحصاءات_ريكورد_ترامبولين_هيت` | `mutmut.stats.record_trampoline_hit` | دالة |
| `ميوتميوت_إحصاءات_ساف_إحصاءات` | `mutmut.stats.save_stats` | دالة |
| `ميوتميوت_إحصاءات_كالكولات_سوماري_إحصاءات` | `mutmut.stats.calculate_summary_stats` | دالة |
| `ميوتميوت_إحصاءات_كوليكت_حالة` | `mutmut.stats.collect_stat` | دالة |
| `ميوتميوت_رونيرس_كسديست_وركير_بيتيست_حمّل_ينيتيال_كونفتيستس` | `mutmut.runners.xdist_worker.pytest_load_initial_conftests` | دالة |
| `ميوتميوت_رونيرس_كسديست_وركير_بيتيست_كونفيجور` | `mutmut.runners.xdist_worker.pytest_configure` | دالة |
| `ميوتميوت_رونيرس_كسديست_وركير_وركير_إحصاءات_كوليكتور` | `mutmut.runners.xdist_worker.WorkerStatsCollector` | دالة |
| `ميوتميوت_رونيرس_كسديست_وركير_وركير_إحصاءات_كوليكتور_بيتيست_رونتيست_تيردون` | `mutmut.runners.xdist_worker.WorkerStatsCollector.pytest_runtest_teardown` | دالة |
| `ميوتميوت_رونيرس_كسديست_وركير_وركير_إحصاءات_كوليكتور_بيتيست_سيسيونفينيش` | `mutmut.runners.xdist_worker.WorkerStatsCollector.pytest_sessionfinish` | دالة |
| `ميوتميوت_رونيرس_كسديست_وركير_وركير_إحصاءات_كوليكتور_بيتيست_كوليكتيون_فينيش` | `mutmut.runners.xdist_worker.WorkerStatsCollector.pytest_collection_finish` | دالة |
| `ميوتميوت_رونيرس_هارنيس_باد_تيست_يكسيكوتيون_كوماندس_استثناء` | `mutmut.runners.harness.BadTestExecutionCommandsException` | دالة |
| `ميوتميوت_رونيرس_هارنيس_بيتيست_رونير` | `mutmut.runners.harness.PytestRunner` | دالة |
| `ميوتميوت_رونيرس_هارنيس_بيتيست_رونير_شغّل_إحصاءات` | `mutmut.runners.harness.PytestRunner.run_stats` | دالة |
| `ميوتميوت_رونيرس_هارنيس_بيتيست_رونير_شغّل_تيستس` | `mutmut.runners.harness.PytestRunner.run_tests` | دالة |
| `ميوتميوت_رونيرس_هارنيس_بيتيست_رونير_شغّل_فورسيد_فيل` | `mutmut.runners.harness.PytestRunner.run_forced_fail` | دالة |
| `ميوتميوت_رونيرس_هارنيس_بيتيست_رونير_شغّل_كلين_تيستس` | `mutmut.runners.harness.PytestRunner.run_clean_tests` | دالة |
| `ميوتميوت_رونيرس_هارنيس_بيتيست_رونير_قائمة_كل_تيستس` | `mutmut.runners.harness.PytestRunner.list_all_tests` | دالة |
| `ميوتميوت_رونيرس_هارنيس_بيتيست_رونير_كوليكت_مين_تيست_كوفيراج` | `mutmut.runners.harness.PytestRunner.collect_main_test_coverage` | دالة |
| `ميوتميوت_رونيرس_هارنيس_بيتيست_رونير_وارم_وب` | `mutmut.runners.harness.PytestRunner.warm_up` | دالة |
| `ميوتميوت_رونيرس_هارنيس_بيتيست_رونير_يكسيكوت_بيتيست` | `mutmut.runners.harness.PytestRunner.execute_pytest` | دالة |
| `ميوتميوت_رونيرس_هارنيس_تيست_رونير` | `mutmut.runners.harness.TestRunner` | دالة |
| `ميوتميوت_رونيرس_هارنيس_تيست_رونير_بريبار_مين_تيست_شغّل` | `mutmut.runners.harness.TestRunner.prepare_main_test_run` | دالة |
| `ميوتميوت_رونيرس_هارنيس_تيست_رونير_شغّل_إحصاءات` | `mutmut.runners.harness.TestRunner.run_stats` | دالة |
| `ميوتميوت_رونيرس_هارنيس_تيست_رونير_شغّل_تيستس` | `mutmut.runners.harness.TestRunner.run_tests` | دالة |
| `ميوتميوت_رونيرس_هارنيس_تيست_رونير_شغّل_فورسيد_فيل` | `mutmut.runners.harness.TestRunner.run_forced_fail` | دالة |
| `ميوتميوت_رونيرس_هارنيس_تيست_رونير_شغّل_كلين_تيستس` | `mutmut.runners.harness.TestRunner.run_clean_tests` | دالة |
| `ميوتميوت_رونيرس_هارنيس_تيست_رونير_قائمة_كل_تيستس` | `mutmut.runners.harness.TestRunner.list_all_tests` | دالة |
| `ميوتميوت_رونيرس_هارنيس_تيست_رونير_كوليكت_مين_تيست_كوفيراج` | `mutmut.runners.harness.TestRunner.collect_main_test_coverage` | دالة |
| `ميوتميوت_رونيرس_هارنيس_تيست_رونير_وارم_وب` | `mutmut.runners.harness.TestRunner.warm_up` | دالة |
| `ميوتميوت_رونيرس_هارنيس_قائمة_كل_تيستس_نتيجة` | `mutmut.runners.harness.ListAllTestsResult` | دالة |
| `ميوتميوت_رونيرس_هارنيس_قائمة_كل_تيستس_نتيجة_امسح_اوت_وبسوليت_تيست_ناميس` | `mutmut.runners.harness.ListAllTestsResult.clear_out_obsolete_test_names` | دالة |
| `ميوتميوت_رونيرس_هارنيس_قائمة_كل_تيستس_نتيجة_جديد_تيستس` | `mutmut.runners.harness.ListAllTestsResult.new_tests` | دالة |
| `ميوتميوت_رونيرس_هارنيس_كوليكت_تيستس_فيليد_استثناء` | `mutmut.runners.harness.CollectTestsFailedException` | دالة |
| `ميوتميوت_رونيرس_هارنيس_كوليكتيد_تيست_ناميس` | `mutmut.runners.harness.collected_test_names` | دالة |
| `ميوتميوت_رونيرس_هارنيس_هاميت_رونير` | `mutmut.runners.harness.HammettRunner` | دالة |
| `ميوتميوت_رونيرس_هارنيس_هاميت_رونير_بريبار_مين_تيست_شغّل` | `mutmut.runners.harness.HammettRunner.prepare_main_test_run` | دالة |
| `ميوتميوت_رونيرس_هارنيس_هاميت_رونير_شغّل_إحصاءات` | `mutmut.runners.harness.HammettRunner.run_stats` | دالة |
| `ميوتميوت_رونيرس_هارنيس_هاميت_رونير_شغّل_تيستس` | `mutmut.runners.harness.HammettRunner.run_tests` | دالة |
| `ميوتميوت_رونيرس_هارنيس_هاميت_رونير_شغّل_فورسيد_فيل` | `mutmut.runners.harness.HammettRunner.run_forced_fail` | دالة |
| `ميوتميوت_رونيرس_هارنيس_ونوسيد` | `mutmut.runners.harness.unused` | دالة |
| `ميوتميوت_كود_كوفيراج_جاثير_كوفيراج` | `mutmut.code_coverage.gather_coverage` | دالة |
| `ميوتميوت_كود_كوفيراج_جلب_كوفيريد_أسطر_فور_ملف` | `mutmut.code_coverage.get_covered_lines_for_file` | دالة |
| `ميوتميوت_كود_كوفيراج_جلب_يكسكلوديد_أسطر_فور_ملف` | `mutmut.code_coverage.get_excluded_lines_for_file` | دالة |
| `ميوتميوت_كود_كوفيراج_كوفيراج_معلومات` | `mutmut.code_coverage.CoverageInfo` | دالة |
| `ميوتميوت_كور_موتموت_استدعاء_ستاك` | `mutmut.core.MutmutCallStack` | دالة |
| `ميوتميوت_كور_موتموت_استدعاء_ستاك_جلب` | `mutmut.core.MutmutCallStack.get` | دالة |
| `ميوتميوت_كور_موتموت_استدعاء_ستاك_ريسيت` | `mutmut.core.MutmutCallStack.reset` | دالة |
| `ميوتميوت_كور_موتموت_استدعاء_ستاك_ضبط` | `mutmut.core.MutmutCallStack.set` | دالة |
| `ميوتميوت_كور_موتموت_بروجراماتيك_فيل_استثناء` | `mutmut.core.MutmutProgrammaticFailException` | دالة |
| `ميوتميوت_كونفيجوراتيون_إعداد` | `mutmut.configuration.Config` | دالة |
| `ميوتميوت_كونفيجوراتيون_إعداد_2` | `mutmut.configuration.config` | دالة |
| `ميوتميوت_كونفيجوراتيون_إعداد_إعداد_فينجيربرينت` | `mutmut.configuration.Config.config_fingerprint` | دالة |
| `ميوتميوت_كونفيجوراتيون_إعداد_شاولد_موتات` | `mutmut.configuration.Config.should_mutate` | دالة |
| `ميوتميوت_كونفيجوراتيون_إعداد_شاولد_موتات_نوع` | `mutmut.configuration.Config.should_mutate_type` | دالة |
| `ميوتميوت_كونفيجوراتيون_بروسيس_يسولاتيون` | `mutmut.configuration.ProcessIsolation` | دالة |
| `ميوتميوت_كونفيجوراتيون_جلب_موتانتس_دير` | `mutmut.configuration.get_mutants_dir` | دالة |
| `ميوتميوت_كونفيجوراتيون_ريسيت_إعداد` | `mutmut.configuration.reset_config` | دالة |
| `ميوتميوت_كونفيجوراتيون_فورك_سيرفير_وارموب` | `mutmut.configuration.ForkServerWarmup` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_بارس_خطأ` | `mutmut.mutation.pragma_handling.PragmaParseError` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور` | `mutmut.mutation.pragma_handling.PragmaVisitor` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_بارينثيسيزيد_وهيتيسباك` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_ParenthesizedWhitespace` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_تري` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_Try` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_تري_ستار` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_TryStar` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_سيمبل_ستاتيمينت_سطر` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_SimpleStatementLine` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_طابق` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_Match` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_طابق_كاس` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_MatchCase` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_فور` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_For` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_فونكتيون_ديف` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_FunctionDef` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_فينالي` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_Finally` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_كلاس_ديف` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_ClassDef` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_مودول` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_Module` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_وهيل` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_While` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_ويث` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_With` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_يف` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_If` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_يكسيبت_ستار_هاندلير` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_ExceptStarHandler` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_يكسيبت_هاندلير` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_ExceptHandler` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_يلس` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_Else` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_فيسيت_يندينتيد_بلوك` | `mutmut.mutation.pragma_handling.PragmaVisitor.visit_IndentedBlock` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_براجما_فيسيتور_ليف_مودول` | `mutmut.mutation.pragma_handling.PragmaVisitor.leave_Module` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_جلب_أسطر_يجنوريد_حسب_باتيرن` | `mutmut.mutation.pragma_handling.get_lines_ignored_by_pattern` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_جلب_يجنوريد_أسطر` | `mutmut.mutation.pragma_handling.get_ignored_lines` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_ستاتيمينت_يكسباندير` | `mutmut.mutation.pragma_handling.StatementExpander` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_ستاتيمينت_يكسباندير_عند_فيسيت` | `mutmut.mutation.pragma_handling.StatementExpander.on_visit` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_يجنوريد_كود` | `mutmut.mutation.pragma_handling.IgnoredCode` | دالة |
| `ميوتميوت_موتاتيون_براجما_هاندلينج_يكسباند_إلى_فول_ستاتيمينتس` | `mutmut.mutation.pragma_handling.expand_to_full_statements` | دالة |
| `ميوتميوت_موتاتيون_بيانات_اقرأ_سطر_سبانس` | `mutmut.mutation.data.read_line_spans` | دالة |
| `ميوتميوت_موتاتيون_بيانات_ساورك_سبان` | `mutmut.mutation.data.SourceSpan` | دالة |
| `ميوتميوت_موتاتيون_بيانات_ساورك_سبان_يحتوي` | `mutmut.mutation.data.SourceSpan.contains` | دالة |
| `ميوتميوت_موتاتيون_بيانات_ساورك_ملف_موتاتيون_بيانات` | `mutmut.mutation.data.SourceFileMutationData` | دالة |
| `ميوتميوت_موتاتيون_بيانات_ساورك_ملف_موتاتيون_بيانات_حمّل` | `mutmut.mutation.data.SourceFileMutationData.load` | دالة |
| `ميوتميوت_موتاتيون_بيانات_ساورك_ملف_موتاتيون_بيانات_ساف` | `mutmut.mutation.data.SourceFileMutationData.save` | دالة |
| `ميوتميوت_موتاتيون_بيانات_ساورك_ملف_موتاتيون_بيانات_شادويد_حسب_مفتاح` | `mutmut.mutation.data.SourceFileMutationData.shadowed_by_key` | دالة |
| `ميوتميوت_موتاتيون_بيانات_سطر_سبان` | `mutmut.mutation.data.LineSpan` | دالة |
| `ميوتميوت_موتاتيون_بيانات_موتانت_سطر_سبانس` | `mutmut.mutation.data.MutantLineSpans` | دالة |
| `ميوتميوت_موتاتيون_بيانات_موتانت_سطر_سبانس_اقرأ_فونكتيون_ساورسيس` | `mutmut.mutation.data.MutantLineSpans.read_function_sources` | دالة |
| `ميوتميوت_موتاتيون_بيانات_موتانت_سطر_سبانس_حمّل` | `mutmut.mutation.data.MutantLineSpans.load` | دالة |
| `ميوتميوت_موتاتيون_بيانات_موتانت_سطر_سبانس_ساف` | `mutmut.mutation.data.MutantLineSpans.save` | دالة |
| `ميوتميوت_موتاتيون_ترامبولين_تيمبلاتيس_بويلد_موتانتس_قاموس_اند_اسم` | `mutmut.mutation.trampoline_templates.build_mutants_dict_and_name` | دالة |
| `ميوتميوت_موتاتيون_ترامبولين_تيمبلاتيس_مانجل_فونكتيون_اسم` | `mutmut.mutation.trampoline_templates.mangle_function_name` | دالة |
| `ميوتميوت_موتاتيون_ترامبولين_جلب_ديبيندينسي_تراكينج_ديبث` | `mutmut.mutation.trampoline.get_dependency_tracking_depth` | دالة |
| `ميوتميوت_موتاتيون_ترامبولين_جلب_كلاس_اتريبوت` | `mutmut.mutation.trampoline.get_class_attribute` | دالة |
| `ميوتميوت_موتاتيون_ترامبولين_جلب_موتانت_وندير_تيست` | `mutmut.mutation.trampoline.get_mutant_under_test` | دالة |
| `ميوتميوت_موتاتيون_ترامبولين_ضبط_ديبيندينسي_تراكينج_ديبث` | `mutmut.mutation.trampoline.set_dependency_tracking_depth` | دالة |
| `ميوتميوت_موتاتيون_ترامبولين_ضبط_موتانت_وندير_تيست` | `mutmut.mutation.trampoline.set_mutant_under_test` | دالة |
| `ميوتميوت_موتاتيون_ترامبولين_وراب_ين_ترامبولين` | `mutmut.mutation.trampoline.wrap_in_trampoline` | دالة |
| `ميوتميوت_موتاتيون_ديف_ابلي_ابلي_موتانت` | `mutmut.mutation.diff_apply.apply_mutant` | دالة |
| `ميوتميوت_موتاتيون_ديف_ابلي_اقرأ_فونكتيونس_فروم_فهرس` | `mutmut.mutation.diff_apply.read_functions_from_index` | دالة |
| `ميوتميوت_موتاتيون_ديف_ابلي_اقرأ_موتانت_فونكتيون` | `mutmut.mutation.diff_apply.read_mutant_function` | دالة |
| `ميوتميوت_موتاتيون_ديف_ابلي_اقرأ_موتانتس_مودول` | `mutmut.mutation.diff_apply.read_mutants_module` | دالة |
| `ميوتميوت_موتاتيون_ديف_ابلي_اقرأ_وريج_مودول` | `mutmut.mutation.diff_apply.read_orig_module` | دالة |
| `ميوتميوت_موتاتيون_ديف_ابلي_اقرأ_وريجينال_فونكتيون` | `mutmut.mutation.diff_apply.read_original_function` | دالة |
| `ميوتميوت_موتاتيون_ديف_ابلي_بارس_جينيراتيد_فونكتيون` | `mutmut.mutation.diff_apply.parse_generated_function` | دالة |
| `ميوتميوت_موتاتيون_ديف_ابلي_جد_توب_ليفيل_فونكتيون_ور_ميثود` | `mutmut.mutation.diff_apply.find_top_level_function_or_method` | دالة |
| `ميوتميوت_موتاتيون_ديف_ابلي_جد_فونكتيون` | `mutmut.mutation.diff_apply.find_function` | دالة |
| `ميوتميوت_موتاتيون_ديف_ابلي_جد_موتانت` | `mutmut.mutation.diff_apply.find_mutant` | دالة |
| `ميوتميوت_موتاتيون_ديف_ابلي_جلب_ديف_فور_موتانت` | `mutmut.mutation.diff_apply.get_diff_for_mutant` | دالة |
| `ميوتميوت_موتاتيون_ديف_ابلي_جينيراتيد_فونكتيون_ناميس` | `mutmut.mutation.diff_apply.generated_function_names` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_إنشاء_موتاتيونس` | `mutmut.mutation.file_mutation.create_mutations` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_اقرأ_سطر` | `mutmut.mutation.file_mutation.read_line` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_اوتير_فونكتيون_بروفيدير` | `mutmut.mutation.file_mutation.OuterFunctionProvider` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_اوتير_فونكتيون_بروفيدير_فيسيت_مودول` | `mutmut.mutation.file_mutation.OuterFunctionProvider.visit_Module` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_اوتير_فونكتيون_فيسيتور` | `mutmut.mutation.file_mutation.OuterFunctionVisitor` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_اوتير_فونكتيون_فيسيتور_عند_فيسيت` | `mutmut.mutation.file_mutation.OuterFunctionVisitor.on_visit` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_تشيلد_ريبلاسيمينت_ترانسفورمير` | `mutmut.mutation.file_mutation.ChildReplacementTransformer` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_تشيلد_ريبلاسيمينت_ترانسفورمير_عند_فيسيت` | `mutmut.mutation.file_mutation.ChildReplacementTransformer.on_visit` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_تشيلد_ريبلاسيمينت_ترانسفورمير_عند_ليف` | `mutmut.mutation.file_mutation.ChildReplacementTransformer.on_leave` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_جلب_ستاتيمينتس_ونتيل_فونك_ور_كلاس` | `mutmut.mutation.file_mutation.get_statements_until_func_or_class` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_جمّع_حسب_توب_ليفيل_نود` | `mutmut.mutation.file_mutation.group_by_top_level_node` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_جمّع_حسب_مسار` | `mutmut.mutation.file_mutation.group_by_path` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_ديب_ريبلاك` | `mutmut.mutation.file_mutation.deep_replace` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_ريندير_اند_كوليكت_سطر_سبانس` | `mutmut.mutation.file_mutation.render_and_collect_line_spans` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_صفّي_موتانتس_ويث_نوع_تشيكير` | `mutmut.mutation.file_mutation.filter_mutants_with_type_checker` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_فونكتيون_ترامبولين_ارانجيمينت` | `mutmut.mutation.file_mutation.function_trampoline_arrangement` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_فيليد_نوع_تشيك_موتانت` | `mutmut.mutation.file_mutation.FailedTypeCheckMutant` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_كوليكت_سطر_سبانس` | `mutmut.mutation.file_mutation.collect_line_spans` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_كومبوت_فونكتيون_هاشيس` | `mutmut.mutation.file_mutation.compute_function_hashes` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_كومبين_موتاتيونس_إلى_ساورك` | `mutmut.mutation.file_mutation.combine_mutations_to_source` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_موتات_ملف_كونتينتس` | `mutmut.mutation.file_mutation.mutate_file_contents` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_موتاتيد_ملف` | `mutmut.mutation.file_mutation.MutatedFile` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_موتاتيد_ميثود_لوكاتيون` | `mutmut.mutation.file_mutation.MutatedMethodLocation` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_موتاتيد_ميثود_لوكاتيونس` | `mutmut.mutation.file_mutation.mutated_method_locations` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_موتاتيون` | `mutmut.mutation.file_mutation.Mutation` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_موتاتيون_فيسيتور` | `mutmut.mutation.file_mutation.MutationVisitor` | دالة |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_موتاتيون_فيسيتور_عند_فيسيت` | `mutmut.mutation.file_mutation.MutationVisitor.on_visit` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_احذف_وناري_وبس` | `mutmut.mutation.mutators.operator_remove_unary_ops` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_ارج_ريموفال` | `mutmut.mutation.mutators.operator_arg_removal` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_اسم` | `mutmut.mutation.mutators.operator_name` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_اسيجنمينت` | `mutmut.mutation.mutators.operator_assignment` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_اوجمينتيد_اسيجنمينت` | `mutmut.mutation.mutators.operator_augmented_assignment` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_رقم` | `mutmut.mutation.mutators.operator_number` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_سواب_وب` | `mutmut.mutation.mutators.operator_swap_op` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_طابق` | `mutmut.mutation.mutators.operator_match` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_قاموس_ارجومينتس` | `mutmut.mutation.mutators.operator_dict_arguments` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_كيوردس` | `mutmut.mutation.mutators.operator_keywords` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_لامبدا` | `mutmut.mutation.mutators.operator_lambda` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_متماثل_نص_ميثودس_سواب` | `mutmut.mutation.mutators.operator_symmetric_string_methods_swap` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_نص_لوير` | `mutmut.mutation.mutators.operator_string_lower` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_نص_وبير` | `mutmut.mutation.mutators.operator_string_upper` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_نص_وراب` | `mutmut.mutation.mutators.operator_string_wrap` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_ونسيميتريكال_نص_ميثودس_سواب` | `mutmut.mutation.mutators.operator_unsymmetrical_string_methods_swap` | دالة |
| `ميوتميوت_موتاتيون_موتاتورس_وبيراتور_يف_يكسب` | `mutmut.mutation.mutators.operator_if_exp` | دالة |
| `ميوتميوت_موديلس_ريسولتس_إحصاءات_نتيجة` | `mutmut.models.results.StatsResult` | دالة |
| `ميوتميوت_موديلس_ريسولتس_إحصاءات_نتيجة_إلى_قاموس` | `mutmut.models.results.StatsResult.to_dict` | دالة |
| `ميوتميوت_موديلس_ريسولتس_إحصاءات_نتيجة_فروم_قاموس` | `mutmut.models.results.StatsResult.from_dict` | دالة |
| `ميوتميوت_نوع_تشيكينج_بارس_بيريغت_ريبورت` | `mutmut.type_checking.parse_pyright_report` | دالة |
| `ميوتميوت_نوع_تشيكينج_بارس_بيريفلي_ريبورت` | `mutmut.type_checking.parse_pyrefly_report` | دالة |
| `ميوتميوت_نوع_تشيكينج_بارس_تي_ريبورت` | `mutmut.type_checking.parse_ty_report` | دالة |
| `ميوتميوت_نوع_تشيكينج_بارس_ميبي_ريبورت` | `mutmut.type_checking.parse_mypy_report` | دالة |
| `ميوتميوت_نوع_تشيكينج_شغّل_نوع_تشيكير` | `mutmut.type_checking.run_type_checker` | دالة |
| `ميوتميوت_نوع_تشيكينج_نوع_تشيكينج_خطأ` | `mutmut.type_checking.TypeCheckingError` | دالة |
| `ميوتميوت_وتيلس_تسجيل_وتيلس_جلب_سجل_ملف_مسار` | `mutmut.utils.logging_utils.get_log_file_path` | دالة |
| `ميوتميوت_وتيلس_تسجيل_وتيلس_جلب_لوجير` | `mutmut.utils.logging_utils.get_logger` | دالة |
| `ميوتميوت_وتيلس_تسجيل_وتيلس_سيتوب_ملف_تسجيل` | `mutmut.utils.logging_utils.setup_file_logging` | دالة |
| `ميوتميوت_وتيلس_فورمات_وتيلس_بارس_موتانت_مفتاح` | `mutmut.utils.format_utils.parse_mutant_key` | دالة |
| `ميوتميوت_وتيلس_فورمات_وتيلس_جلب_موتانت_اسم` | `mutmut.utils.format_utils.get_mutant_name` | دالة |
| `ميوتميوت_وتيلس_فورمات_وتيلس_جلب_مودول_فروم_مفتاح` | `mutmut.utils.format_utils.get_module_from_key` | دالة |
| `ميوتميوت_وتيلس_فورمات_وتيلس_ستريب_بريفيكس` | `mutmut.utils.format_utils.strip_prefix` | دالة |
| `ميوتميوت_وتيلس_فورمات_وتيلس_ماك_موتانت_مفتاح` | `mutmut.utils.format_utils.make_mutant_key` | دالة |
| `ميوتميوت_وتيلس_فورمات_وتيلس_مانجليد_اسم_فروم_موتانت_اسم` | `mutmut.utils.format_utils.mangled_name_from_mutant_name` | دالة |
| `ميوتميوت_وتيلس_فورمات_وتيلس_هل_موتاتيد_ميثود_اسم` | `mutmut.utils.format_utils.is_mutated_method_name` | دالة |
| `ميوتميوت_وتيلس_فورمات_وتيلس_هل_موتموت_جينيراتيد_اسم` | `mutmut.utils.format_utils.is_mutmut_generated_name` | دالة |
| `ميوتميوت_وتيلس_فورمات_وتيلس_وريج_فونكتيون_اند_كلاس_ناميس_فروم_مفتاح` | `mutmut.utils.format_utils.orig_function_and_class_names_from_key` | دالة |
| `ميوتميوت_وتيلس_ملف_وتيلس_انسخ_السو_انسخ_فيليس` | `mutmut.utils.file_utils.copy_also_copy_files` | دالة |
| `ميوتميوت_وتيلس_ملف_وتيلس_انسخ_سرك_دير` | `mutmut.utils.file_utils.copy_src_dir` | دالة |
| `ميوتميوت_وتيلس_ملف_وتيلس_تشانج_كود` | `mutmut.utils.file_utils.change_cwd` | دالة |
| `ميوتميوت_وتيلس_ملف_وتيلس_سيتوب_ساورك_باثس` | `mutmut.utils.file_utils.setup_source_paths` | دالة |
| `ميوتميوت_وتيلس_ملف_وتيلس_موتاتيد_ساورك_باثس` | `mutmut.utils.file_utils.mutated_source_paths` | دالة |
| `ميوتميوت_وتيلس_ملف_وتيلس_والك_ساورك_فيليس` | `mutmut.utils.file_utils.walk_source_files` | دالة |
| `ميوتميوت_وتيلس_ملف_وتيلس_والك_كل_فيليس` | `mutmut.utils.file_utils.walk_all_files` | دالة |
| `ميوتميوت_وتيلس_ملف_وتيلس_والك_موتاتابل_فيليس` | `mutmut.utils.file_utils.walk_mutatable_files` | دالة |
| `ميوتميوت_وركيرس_سباون_وركير_مين` | `mutmut.workers.spawn_worker.main` | دالة |
| `ميوتميوت_وركيرس_مهلة_ريجيستير_مهلة` | `mutmut.workers.timeout.register_timeout` | دالة |
| `ميوتميوت_وي_بروس_شغّل_نتيجة_بروسير` | `mutmut.ui.browse.run_result_browser` | دالة |
| `ميوتميوت_وي_تيرمينال_ستاتوس_برينتير` | `mutmut.ui.terminal.status_printer` | دالة |
| `ميوتميوت_إحصاءات_سوسبيسياوس_EXIT_CODE` | `mutmut.stats.SUSPICIOUS_EXIT_CODE` | ثابت |
| `ميوتميوت_رونيرس_كسديست_وركير_TESTS_BY_فونكتيون` | `mutmut.runners.xdist_worker.TESTS_BY_FUNCTION` | ثابت |
| `ميوتميوت_رونيرس_كسديست_وركير_بروجيكت_ROOT` | `mutmut.runners.xdist_worker.PROJECT_ROOT` | ثابت |
| `ميوتميوت_رونيرس_كسديست_وركير_بريفيكس` | `mutmut.runners.xdist_worker.PREFIX` | ثابت |
| `ميوتميوت_رونيرس_كسديست_وركير_فونكتيون_ديبيندينسيس` | `mutmut.runners.xdist_worker.FUNCTION_DEPENDENCIES` | ثابت |
| `ميوتميوت_رونيرس_هارنيس_TYPE_تشيكينج` | `mutmut.runners.harness.TYPE_CHECKING` | ثابت |
| `ميوتميوت_كود_كوفيراج_TYPE_تشيكينج` | `mutmut.code_coverage.TYPE_CHECKING` | ثابت |
| `ميوتميوت_كونفيجوراتيون_بروسيس_يسولاتيون_FORK` | `mutmut.configuration.ProcessIsolation.FORK` | ثابت |
| `ميوتميوت_كونفيجوراتيون_بروسيس_يسولاتيون_SPAWN` | `mutmut.configuration.ProcessIsolation.SPAWN` | ثابت |
| `ميوتميوت_كونفيجوراتيون_بروسيس_يسولاتيون_فوركسيرفير` | `mutmut.configuration.ProcessIsolation.FORKSERVER` | ثابت |
| `ميوتميوت_كونفيجوراتيون_فورك_سيرفير_وارموب_NONE` | `mutmut.configuration.ForkServerWarmup.NONE` | ثابت |
| `ميوتميوت_كونفيجوراتيون_فورك_سيرفير_وارموب_كوليكت` | `mutmut.configuration.ForkServerWarmup.COLLECT` | ثابت |
| `ميوتميوت_كونفيجوراتيون_فورك_سيرفير_وارموب_يمبورت` | `mutmut.configuration.ForkServerWarmup.IMPORT` | ثابت |
| `ميوتميوت_موتاتيون_ترامبولين_تيمبلاتيس_CLASS_NAME_سيباراتور` | `mutmut.mutation.trampoline_templates.CLASS_NAME_SEPARATOR` | ثابت |
| `ميوتميوت_موتاتيون_ترامبولين_تيمبلاتيس_جينيراتيد_ماركير` | `mutmut.mutation.trampoline_templates.GENERATED_MARKER` | ثابت |
| `ميوتميوت_موتاتيون_ملف_موتاتيون_جينيراتيد_ماركير` | `mutmut.mutation.file_mutation.GENERATED_MARKER` | ثابت |
| `ميوتميوت_وتيلس_فورمات_وتيلس_CLASS_NAME_سيباراتور` | `mutmut.utils.format_utils.CLASS_NAME_SEPARATOR` | ثابت |
| `ميوتميوت_وركيرس_سباون_وركير_وركير_ERROR_EXIT_CODE` | `mutmut.workers.spawn_worker.WORKER_ERROR_EXIT_CODE` | ثابت |
