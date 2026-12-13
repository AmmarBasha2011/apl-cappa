# مكتبة cappa للغة APL

مكتبة cappa للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `cappa`.

## التثبيت

```
عمار مكتبة تحميل cappa
```

أو من داخل مشروعك:

```apl
استورد cappa
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `cappa`، فلازم تكون متسطبة:

```
pip install cappa
```

## الكلمات اللي بتضيفها

**235 عنصراً عربياً** (الدوال: 225، الثوابت: 10).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كابا_أساس_إنشاء_فيرسيون_ارج` | `cappa.base.create_version_arg` | دالة |
| `كابا_أساس_إنشاء_كومبليتيون_ارج` | `cappa.base.create_completion_arg` | دالة |
| `كابا_أساس_إنشاء_هيلب_ارج` | `cappa.base.create_help_arg` | دالة |
| `كابا_أساس_بارس` | `cappa.base.parse` | دالة |
| `كابا_أساس_بارس_اسينك` | `cappa.base.parse_async` | دالة |
| `كابا_أساس_بارس_كوماند` | `cappa.base.parse_command` | دالة |
| `كابا_أساس_كوليكت` | `cappa.base.collect` | دالة |
| `كابا_أساس_كوماند` | `cappa.base.command` | دالة |
| `كابا_أساس_ينفوك` | `cappa.base.invoke` | دالة |
| `كابا_أساس_ينفوك_اسينك` | `cappa.base.invoke_async` | دالة |
| `كابا_أنواع_بارس_نتيجة` | `cappa.types.ParseResult` | دالة |
| `كابا_أنواع_باكيند` | `cappa.types.Backend` | دالة |
| `كابا_أنواع_فونك_ور_كلاس_مزخرف` | `cappa.types.FuncOrClassDecorator` | دالة |
| `كابا_ارج_ارج` | `cappa.arg.Arg` | دالة |
| `كابا_ارج_ارج_اكتيون` | `cappa.arg.ArgAction` | دالة |
| `كابا_ارج_ارج_اكتيون_ميتا_اكتيونس` | `cappa.arg.ArgAction.meta_actions` | دالة |
| `كابا_ارج_ارج_اكتيون_هل_كوستوم` | `cappa.arg.ArgAction.is_custom` | دالة |
| `كابا_ارج_ارج_اكتيون_هل_نون_قيمة_كونسومينج` | `cappa.arg.ArgAction.is_non_value_consuming` | دالة |
| `كابا_ارج_ارج_ديستروكتوريد` | `cappa.arg.Arg.destructured` | دالة |
| `كابا_ارج_ارج_كوليكت` | `cappa.arg.Arg.collect` | دالة |
| `كابا_ارج_ارج_نورماليز` | `cappa.arg.Arg.normalize` | دالة |
| `كابا_ارج_جمّع` | `cappa.arg.Group` | دالة |
| `كابا_ارج_جمّع_ديف` | `cappa.arg.Group.diff` | دالة |
| `كابا_ارج_جمّع_مفتاح` | `cappa.arg.Group.key` | دالة |
| `كابا_ارج_جمّع_ينفير` | `cappa.arg.Group.infer` | دالة |
| `كابا_ارج_فيريفي_نوع_كومباتيبيليتي` | `cappa.arg.verify_type_compatibility` | دالة |
| `كابا_ارج_فينال_ارج` | `cappa.arg.FinalArg` | دالة |
| `كابا_ارج_فينال_ارج_بارس` | `cappa.arg.FinalArg.parse` | دالة |
| `كابا_ارج_فينال_ارج_طبّق_نتيجة` | `cappa.arg.FinalArg.map_result` | دالة |
| `كابا_ارج_فينال_ارج_ناميس` | `cappa.arg.FinalArg.names` | دالة |
| `كابا_ارج_فينال_ارج_ناميس_نص` | `cappa.arg.FinalArg.names_str` | دالة |
| `كابا_ارج_فينال_ارج_هل_خيار` | `cappa.arg.FinalArg.is_option` | دالة |
| `كابا_ارج_نوم_ارجس` | `cappa.arg.NumArgs` | دالة |
| `كابا_ارج_نوم_ارجس_راو_ن` | `cappa.arg.NumArgs.raw_n` | دالة |
| `كابا_ارج_نوم_ارجس_ونباونديد` | `cappa.arg.NumArgs.unbounded` | دالة |
| `كابا_ارج_نوم_ارجس_ينفير` | `cappa.arg.NumArgs.infer` | دالة |
| `كابا_ارج_يكسبلود_نيجاتيد_منطقي_ارجس` | `cappa.arg.explode_negated_bool_args` | دالة |
| `كابا_ارج_ينفير_افتراضي` | `cappa.arg.infer_default` | دالة |
| `كابا_ارج_ينفير_اكتيون` | `cappa.arg.infer_action` | دالة |
| `كابا_ارج_ينفير_بارس` | `cappa.arg.infer_parse` | دالة |
| `كابا_ارج_ينفير_تشويسيس` | `cappa.arg.infer_choices` | دالة |
| `كابا_ارج_ينفير_ريكويريد` | `cappa.arg.infer_required` | دالة |
| `كابا_ارج_ينفير_شورت` | `cappa.arg.infer_short` | دالة |
| `كابا_ارج_ينفير_فيلد_اسم` | `cappa.arg.infer_field_name` | دالة |
| `كابا_ارج_ينفير_قيمة_اسم` | `cappa.arg.infer_value_name` | دالة |
| `كابا_ارج_ينفير_كومبليتيون` | `cappa.arg.infer_completion` | دالة |
| `كابا_ارج_ينفير_لونج` | `cappa.arg.infer_long` | دالة |
| `كابا_ارج_ينفير_هيلب` | `cappa.arg.infer_help` | دالة |
| `كابا_ارج_ينفير_يملك_قيمة` | `cappa.arg.infer_has_value` | دالة |
| `كابا_ارجبارس_أضف_ارجومينت` | `cappa.argparse.add_argument` | دالة |
| `كابا_ارجبارس_أضف_ارجومينتس` | `cappa.argparse.add_arguments` | دالة |
| `كابا_ارجبارس_أضف_ديبريكاتيد_كوارج` | `cappa.argparse.add_deprecated_kwarg` | دالة |
| `كابا_ارجبارس_أضف_سوبكوماندس` | `cappa.argparse.add_subcommands` | دالة |
| `كابا_ارجبارس_إلى_قاموس` | `cappa.argparse.to_dict` | دالة |
| `كابا_ارجبارس_إنشاء_بارسير` | `cappa.argparse.create_parser` | دالة |
| `كابا_ارجبارس_اربط_هيلب` | `cappa.argparse.join_help` | دالة |
| `كابا_ارجبارس_ارجومينت_بارسير` | `cappa.argparse.ArgumentParser` | دالة |
| `كابا_ارجبارس_ارجومينت_بارسير_برينت_هيلب` | `cappa.argparse.ArgumentParser.print_help` | دالة |
| `كابا_ارجبارس_ارجومينت_بارسير_خطأ` | `cappa.argparse.ArgumentParser.error` | دالة |
| `كابا_ارجبارس_ارجومينت_بارسير_يكسيت` | `cappa.argparse.ArgumentParser.exit` | دالة |
| `كابا_ارجبارس_باكيند` | `cappa.argparse.backend` | دالة |
| `كابا_ارجبارس_باكيند_نوم_ارجس` | `cappa.argparse.backend_num_args` | دالة |
| `كابا_ارجبارس_جلب_اكتيون` | `cappa.argparse.get_action` | دالة |
| `كابا_ارجبارس_كوستوم_اكتيون` | `cappa.argparse.custom_action` | دالة |
| `كابا_ارجبارس_نيستيدسباك` | `cappa.argparse.Nestedspace` | دالة |
| `كابا_افتراضي_افتراضي` | `cappa.default.Default` | دالة |
| `كابا_افتراضي_افتراضي_فالباك_إلى` | `cappa.default.Default.fallback_to` | دالة |
| `كابا_افتراضي_افتراضي_فالباك_فروم` | `cappa.default.Default.fallback_from` | دالة |
| `كابا_افتراضي_افتراضي_فروم_قيمة` | `cappa.default.Default.from_value` | دالة |
| `كابا_افتراضي_افتراضي_فورماتير` | `cappa.default.DefaultFormatter` | دالة |
| `كابا_افتراضي_افتراضي_فورماتير_ديسابليد` | `cappa.default.DefaultFormatter.disabled` | دالة |
| `كابا_افتراضي_افتراضي_فورماتير_فروم_ونكنون` | `cappa.default.DefaultFormatter.from_unknown` | دالة |
| `كابا_افتراضي_افتراضي_فورماتير_فورمات_افتراضي` | `cappa.default.DefaultFormatter.format_default` | دالة |
| `كابا_افتراضي_افتراضي_نوع` | `cappa.default.DefaultType` | دالة |
| `كابا_افتراضي_برومبت` | `cappa.default.Prompt` | دالة |
| `كابا_افتراضي_برومبت_فروم_برومبت` | `cappa.default.Prompt.from_prompt` | دالة |
| `كابا_افتراضي_قيمة` | `cappa.default.Value` | دالة |
| `كابا_افتراضي_قيمة_فروم` | `cappa.default.ValueFrom` | دالة |
| `كابا_افتراضي_كونفيرم` | `cappa.default.Confirm` | دالة |
| `كابا_افتراضي_كونفيرم_فروم_كونفيرم` | `cappa.default.Confirm.from_confirm` | دالة |
| `كابا_افتراضي_ينف` | `cappa.default.Env` | دالة |
| `كابا_اوتبوت_اوتبوت` | `cappa.output.Output` | دالة |
| `كابا_اوتبوت_اوتبوت_اكتب` | `cappa.output.Output.write` | دالة |
| `كابا_اوتبوت_اوتبوت_اوتبوت` | `cappa.output.Output.output` | دالة |
| `كابا_اوتبوت_اوتبوت_ثيم` | `cappa.output.Output.theme` | دالة |
| `كابا_اوتبوت_اوتبوت_خطأ` | `cappa.output.Output.error` | دالة |
| `كابا_اوتبوت_اوتبوت_كولور` | `cappa.output.Output.color` | دالة |
| `كابا_اوتبوت_اوتبوت_يكسيت` | `cappa.output.Output.exit` | دالة |
| `كابا_اوتبوت_ريتش_إلى_انسي` | `cappa.output.rich_to_ansi` | دالة |
| `كابا_اوتبوت_هيلب_يكسيت` | `cappa.output.HelpExit` | دالة |
| `كابا_اوتبوت_يكسيت` | `cappa.output.Exit` | دالة |
| `كابا_بارسير_ارج_بيباسيس_اكتيون` | `cappa.parser.arg_bypasses_action` | دالة |
| `كابا_بارسير_ارج_كوليكتيون` | `cappa.parser.ArgCollection` | دالة |
| `كابا_بارسير_ارج_كوليكتيون_اطّلع_قيمة` | `cappa.parser.ArgCollection.peek_value` | دالة |
| `كابا_بارسير_ارج_كوليكتيون_التالي` | `cappa.parser.ArgCollection.next` | دالة |
| `كابا_بارسير_ارج_كوليكتيون_جينيرات_فيرتوال_ارجس` | `cappa.parser.ArgCollection.generate_virtual_args` | دالة |
| `كابا_بارسير_ارج_كوليكتيون_يملك_قيم` | `cappa.parser.ArgCollection.has_values` | دالة |
| `كابا_بارسير_استهلك_ارج` | `cappa.parser.consume_arg` | دالة |
| `كابا_بارسير_استهلك_سوبكوماند` | `cappa.parser.consume_subcommand` | دالة |
| `كابا_بارسير_باد_ارجومينت_خطأ` | `cappa.parser.BadArgumentError` | دالة |
| `كابا_بارسير_بارس` | `cappa.parser.parse` | دالة |
| `كابا_بارسير_بارس_ارجس` | `cappa.parser.parse_args` | دالة |
| `كابا_بارسير_بارس_حالة` | `cappa.parser.ParseState` | دالة |
| `كابا_بارسير_بارس_حالة_بوش_كوماند` | `cappa.parser.ParseState.push_command` | دالة |
| `كابا_بارسير_بارس_حالة_فروم_كوماند` | `cappa.parser.ParseState.from_command` | دالة |
| `كابا_بارسير_بارس_خيار` | `cappa.parser.parse_option` | دالة |
| `كابا_بارسير_بارس_كونتيكست` | `cappa.parser.ParseContext` | دالة |
| `كابا_بارسير_بارس_كونتيكست_التالي_ارجومينت` | `cappa.parser.ParseContext.next_argument` | دالة |
| `كابا_بارسير_بارس_كونتيكست_بروباجاتيد_كونتيكست` | `cappa.parser.ParseContext.propagated_context` | دالة |
| `كابا_بارسير_بارس_كونتيكست_بوش` | `cappa.parser.ParseContext.push` | دالة |
| `كابا_بارسير_بارس_كونتيكست_ريسولف_كونتيكست` | `cappa.parser.ParseContext.resolve_context` | دالة |
| `كابا_بارسير_بارس_كونتيكست_ضبط_نتيجة` | `cappa.parser.ParseContext.set_result` | دالة |
| `كابا_بارسير_بارس_كونتيكست_فروم_كوماند` | `cappa.parser.ParseContext.from_command` | دالة |
| `كابا_بارسير_باكيند` | `cappa.parser.backend` | دالة |
| `كابا_بارسير_تشيك_ديبريكاتيد` | `cappa.parser.check_deprecated` | دالة |
| `كابا_بارسير_تشيك_يكسكلوسيف_جمّع` | `cappa.parser.check_exclusive_group` | دالة |
| `كابا_بارسير_تكرار_ارج_قيم` | `cappa.parser.iter_arg_values` | دالة |
| `كابا_بارسير_ديتيرمين_اكتيون_هاندلير` | `cappa.parser.determine_action_handler` | دالة |
| `كابا_بارسير_راو_ارج` | `cappa.parser.RawArg` | دالة |
| `كابا_بارسير_راو_ارج_فروم_نص` | `cappa.parser.RawArg.from_str` | دالة |
| `كابا_بارسير_راو_خيار` | `cappa.parser.RawOption` | دالة |
| `كابا_بارسير_راو_خيار_إلى_نيجاتيف_رقم` | `cappa.parser.RawOption.to_negative_number` | دالة |
| `كابا_بارسير_راو_خيار_فروم_نص` | `cappa.parser.RawOption.from_str` | دالة |
| `كابا_بارسير_ستور_ألحق` | `cappa.parser.store_append` | دالة |
| `كابا_بارسير_ستور_خطأ` | `cappa.parser.store_false` | دالة |
| `كابا_بارسير_ستور_صحيح` | `cappa.parser.store_true` | دالة |
| `كابا_بارسير_ستور_ضبط` | `cappa.parser.store_set` | دالة |
| `كابا_بارسير_ستور_عدد` | `cappa.parser.store_count` | دالة |
| `كابا_بارسير_فيرسيون_اكتيون` | `cappa.parser.VersionAction` | دالة |
| `كابا_بارسير_فيرسيون_اكتيون_فروم_ارج` | `cappa.parser.VersionAction.from_arg` | دالة |
| `كابا_بارسير_قيمة` | `cappa.parser.Value` | دالة |
| `كابا_بارسير_كومبليتيون_اكتيون` | `cappa.parser.CompletionAction` | دالة |
| `كابا_بارسير_كومبليتيون_اكتيون_فروم_قيمة` | `cappa.parser.CompletionAction.from_value` | دالة |
| `كابا_بارسير_هيلب_اكتيون` | `cappa.parser.HelpAction` | دالة |
| `كابا_بارسير_هيلب_اكتيون_فروم_بارس_حالة` | `cappa.parser.HelpAction.from_parse_state` | دالة |
| `كابا_تيبينج_اسيرت_نوع` | `cappa.typing.assert_type` | دالة |
| `كابا_تيبينج_جد_انوتاتيونس` | `cappa.typing.find_annotations` | دالة |
| `كابا_تيبينج_جلب_ميثود_كلاس` | `cappa.typing.get_method_class` | دالة |
| `كابا_تيبينج_دوك_نوع` | `cappa.typing.DocType` | دالة |
| `كابا_تيبينج_ديتيكت_تشويسيس` | `cappa.typing.detect_choices` | دالة |
| `كابا_حالة_أساس_تيبيد_قاموس` | `cappa.state.BaseTypedDict` | دالة |
| `كابا_حالة_حالة` | `cappa.state.State` | دالة |
| `كابا_حالة_حالة_جلب` | `cappa.state.State.get` | دالة |
| `كابا_حالة_حالة_ضبط` | `cappa.state.State.set` | دالة |
| `كابا_حالة_حالة_ينسور` | `cappa.state.State.ensure` | دالة |
| `كابا_دوكسترينج_جلب_اتريبوت_دوكسترينجس` | `cappa.docstring.get_attribute_docstrings` | دالة |
| `كابا_دوكسترينج_جلب_دوك` | `cappa.docstring.get_doc` | دالة |
| `كابا_دوكسترينج_كلاس_هيلب_نص` | `cappa.docstring.ClassHelpText` | دالة |
| `كابا_دوكسترينج_كلاس_هيلب_نص_كوليكت` | `cappa.docstring.ClassHelpText.collect` | دالة |
| `كابا_ديستروكتور_ديستروكتور` | `cappa.destructure.Destructure` | دالة |
| `كابا_ديستروكتور_ديستروكتور_كوليكت` | `cappa.destructure.Destructure.collect` | دالة |
| `كابا_ديستروكتور_فينال_ديستروكتور` | `cappa.destructure.FinalDestructure` | دالة |
| `كابا_ديستروكتور_فينال_ديستروكتور_طبّق_نتيجة` | `cappa.destructure.FinalDestructure.map_result` | دالة |
| `كابا_ديستروكتور_فينال_ديستروكتور_يكسبلود_ارجس` | `cappa.destructure.FinalDestructure.explode_args` | دالة |
| `كابا_سوبكوماند_بويلد_الياس_طبّق` | `cappa.subcommand.build_alias_map` | دالة |
| `كابا_سوبكوماند_سوبكوماند` | `cappa.subcommand.Subcommand` | دالة |
| `كابا_سوبكوماند_سوبكوماند_ديتيكت` | `cappa.subcommand.Subcommand.detect` | دالة |
| `كابا_سوبكوماند_سوبكوماند_نورماليز` | `cappa.subcommand.Subcommand.normalize` | دالة |
| `كابا_سوبكوماند_فينال_سوبكوماند` | `cappa.subcommand.FinalSubcommand` | دالة |
| `كابا_سوبكوماند_فينال_سوبكوماند_افيلابل_خيارات` | `cappa.subcommand.FinalSubcommand.available_options` | دالة |
| `كابا_سوبكوماند_فينال_سوبكوماند_ريسولف_اسم` | `cappa.subcommand.FinalSubcommand.resolve_name` | دالة |
| `كابا_سوبكوماند_فينال_سوبكوماند_طبّق_نتيجة` | `cappa.subcommand.FinalSubcommand.map_result` | دالة |
| `كابا_سوبكوماند_فينال_سوبكوماند_فيسيبل_الياسيس_فور` | `cappa.subcommand.FinalSubcommand.visible_aliases_for` | دالة |
| `كابا_سوبكوماند_فينال_سوبكوماند_كل_فيسيبل_ناميس` | `cappa.subcommand.FinalSubcommand.all_visible_names` | دالة |
| `كابا_سوبكوماند_فينال_سوبكوماند_كومبليتيون` | `cappa.subcommand.FinalSubcommand.completion` | دالة |
| `كابا_سوبكوماند_فينال_سوبكوماند_ناميس` | `cappa.subcommand.FinalSubcommand.names` | دالة |
| `كابا_سوبكوماند_فينال_سوبكوماند_ناميس_نص` | `cappa.subcommand.FinalSubcommand.names_str` | دالة |
| `كابا_سوبكوماند_ينفير_أنواع` | `cappa.subcommand.infer_types` | دالة |
| `كابا_سوبكوماند_ينفير_جمّع` | `cappa.subcommand.infer_group` | دالة |
| `كابا_سوبكوماند_ينفير_خيارات` | `cappa.subcommand.infer_options` | دالة |
| `كابا_سوبكوماند_ينفير_ريكويريد` | `cappa.subcommand.infer_required` | دالة |
| `كابا_كلاس_ينسبيكت_اترس_فيلد` | `cappa.class_inspect.AttrsField` | دالة |
| `كابا_كلاس_ينسبيكت_اترس_فيلد_كوليكت` | `cappa.class_inspect.AttrsField.collect` | دالة |
| `كابا_كلاس_ينسبيكت_بيدانتيك_V_1_فيلد` | `cappa.class_inspect.PydanticV1Field` | دالة |
| `كابا_كلاس_ينسبيكت_بيدانتيك_V_1_فيلد_كوليكت` | `cappa.class_inspect.PydanticV1Field.collect` | دالة |
| `كابا_كلاس_ينسبيكت_بيدانتيك_V_2_داتاكلاس_فيلد` | `cappa.class_inspect.PydanticV2DataclassField` | دالة |
| `كابا_كلاس_ينسبيكت_بيدانتيك_V_2_داتاكلاس_فيلد_كوليكت` | `cappa.class_inspect.PydanticV2DataclassField.collect` | دالة |
| `كابا_كلاس_ينسبيكت_بيدانتيك_V_2_فيلد` | `cappa.class_inspect.PydanticV2Field` | دالة |
| `كابا_كلاس_ينسبيكت_بيدانتيك_V_2_فيلد_كوليكت` | `cappa.class_inspect.PydanticV2Field.collect` | دالة |
| `كابا_كلاس_ينسبيكت_جلب_كوماند` | `cappa.class_inspect.get_command` | دالة |
| `كابا_كلاس_ينسبيكت_جلب_كوماند_كابابل_وبجيكت` | `cappa.class_inspect.get_command_capable_object` | دالة |
| `كابا_كلاس_ينسبيكت_داتاكلاس_فيلد` | `cappa.class_inspect.DataclassField` | دالة |
| `كابا_كلاس_ينسبيكت_داتاكلاس_فيلد_كوليكت` | `cappa.class_inspect.DataclassField.collect` | دالة |
| `كابا_كلاس_ينسبيكت_ديتيكت` | `cappa.class_inspect.detect` | دالة |
| `كابا_كلاس_ينسبيكت_فيلد` | `cappa.class_inspect.Field` | دالة |
| `كابا_كلاس_ينسبيكت_فيلدس` | `cappa.class_inspect.fields` | دالة |
| `كابا_كلاس_ينسبيكت_كلاس_أنواع` | `cappa.class_inspect.ClassTypes` | دالة |
| `كابا_كلاس_ينسبيكت_كلاس_أنواع_فروم_كلس` | `cappa.class_inspect.ClassTypes.from_cls` | دالة |
| `كابا_كلاس_ينسبيكت_كوليكت_ميثود_سوبكوماندس` | `cappa.class_inspect.collect_method_subcommands` | دالة |
| `كابا_كلاس_ينسبيكت_مسجسبيك_فيلد` | `cappa.class_inspect.MsgspecField` | دالة |
| `كابا_كلاس_ينسبيكت_مسجسبيك_فيلد_كوليكت` | `cappa.class_inspect.MsgspecField.collect` | دالة |
| `كابا_كلاس_ينسبيكت_يكستراكت_داتاكلاس_ميتاداتا` | `cappa.class_inspect.extract_dataclass_metadata` | دالة |
| `كابا_كلاس_ينسبيكت_يملك_كوماند` | `cappa.class_inspect.has_command` | دالة |
| `كابا_كومبليتيون_أساس_بارس_ينكومبليت_كوماند` | `cappa.completion.base.parse_incomplete_command` | دالة |
| `كابا_كومبليتيون_أساس_فورمات_كومبليتيونس` | `cappa.completion.base.format_completions` | دالة |
| `كابا_كومبليتيون_أساس_قسّم_ينكومبليت_كوماند` | `cappa.completion.base.split_incomplete_command` | دالة |
| `كابا_كومبليتيون_أساس_يكسيكوت` | `cappa.completion.base.execute` | دالة |
| `كابا_كومبليتيون_أنواع_شيل_هاندلير` | `cappa.completion.types.ShellHandler` | دالة |
| `كابا_كومبليتيون_أنواع_شيل_هاندلير_باكيند_تيمبلات` | `cappa.completion.types.ShellHandler.backend_template` | دالة |
| `كابا_كومبليتيون_أنواع_كومبليتيون` | `cappa.completion.types.Completion` | دالة |
| `كابا_كومبليتيون_أنواع_ملف_كومبليتيون` | `cappa.completion.types.FileCompletion` | دالة |
| `كابا_كومبليتيون_كومبليتيرس_كومبليت_تشويسيس` | `cappa.completion.completers.complete_choices` | دالة |
| `كابا_ملف_يو_ملف_نمط` | `cappa.file_io.FileMode` | دالة |
| `كابا_هيلب_أضف_شورت_ارجس` | `cappa.help.add_short_args` | دالة |
| `كابا_هيلب_أضف_لونج_ارجس` | `cappa.help.add_long_args` | دالة |
| `كابا_هيلب_ارج_جمّع` | `cappa.help.ArgGroup` | دالة |
| `كابا_هيلب_ارج_جمّع_كوليكت` | `cappa.help.ArgGroup.collect` | دالة |
| `كابا_هيلب_فورمات_ارج_اسم` | `cappa.help.format_arg_name` | دالة |
| `كابا_هيلب_فورمات_ارجس` | `cappa.help.format_args` | دالة |
| `كابا_هيلب_فورمات_سوبكوماند` | `cappa.help.format_subcommand` | دالة |
| `كابا_هيلب_فورمات_سوبكوماند_ناميس` | `cappa.help.format_subcommand_names` | دالة |
| `كابا_هيلب_فيلد_جمّع` | `cappa.help.FieldGroup` | دالة |
| `كابا_هيلب_هيلب_فورماتابل` | `cappa.help.HelpFormattable` | دالة |
| `كابا_هيلب_هيلب_فورماتابل_شورت` | `cappa.help.HelpFormattable.short` | دالة |
| `كابا_هيلب_هيلب_فورماتابل_لونج` | `cappa.help.HelpFormattable.long` | دالة |
| `كابا_هيلب_هيلب_فورماتير` | `cappa.help.HelpFormatter` | دالة |
| `كابا_هيلب_هيلب_فورماتير_شورت` | `cappa.help.HelpFormatter.short` | دالة |
| `كابا_هيلب_هيلب_فورماتير_لونج` | `cappa.help.HelpFormatter.long` | دالة |
| `كابا_هيلب_هيلب_فورماتير_ويث_ارج_فورمات` | `cappa.help.HelpFormatter.with_arg_format` | دالة |
| `كابا_هيلب_هيلب_فورماتير_ويث_افتراضي_فورمات` | `cappa.help.HelpFormatter.with_default_format` | دالة |
| `كابا_يكست_دوكوتيلس_ريندير_إلى_تيرمينال` | `cappa.ext.docutils.render_to_terminal` | دالة |
| `كابا_يكست_دوكوتيلس_ريندير_إلى_دوكوتيلس` | `cappa.ext.docutils.render_to_docutils` | دالة |
| `كابا_يكست_دوكوتيلس_سيتوب` | `cappa.ext.docutils.setup` | دالة |
| `كابا_يكست_دوكوتيلس_كابا_ديريكتيف` | `cappa.ext.docutils.CappaDirective` | دالة |
| `كابا_يكست_دوكوتيلس_كابا_ديريكتيف_شغّل` | `cappa.ext.docutils.CappaDirective.run` | دالة |
| `كابا_أساس_TYPE_تشيكينج` | `cappa.base.TYPE_CHECKING` | ثابت |
| `كابا_أنواع_TYPE_تشيكينج` | `cappa.types.TYPE_CHECKING` | ثابت |
| `كابا_ارج_TYPE_تشيكينج` | `cappa.arg.TYPE_CHECKING` | ثابت |
| `كابا_ارجبارس_TYPE_تشيكينج` | `cappa.argparse.TYPE_CHECKING` | ثابت |
| `كابا_اوتبوت_TYPE_تشيكينج` | `cappa.output.TYPE_CHECKING` | ثابت |
| `كابا_سوبكوماند_TYPE_تشيكينج` | `cappa.subcommand.TYPE_CHECKING` | ثابت |
| `كابا_كلاس_ينسبيكت_TYPE_تشيكينج` | `cappa.class_inspect.TYPE_CHECKING` | ثابت |
| `كابا_كومبليتيون_أنواع_TYPE_تشيكينج` | `cappa.completion.types.TYPE_CHECKING` | ثابت |
| `كابا_يكست_دوكوتيلس_FONT_فاميلي` | `cappa.ext.docutils.FONT_FAMILY` | ثابت |
| `كابا_يكست_دوكوتيلس_TYPE_تشيكينج` | `cappa.ext.docutils.TYPE_CHECKING` | ثابت |
