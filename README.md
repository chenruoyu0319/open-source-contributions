# Open-source contributions

Merged upstream pull requests and the problems they fixed.

| Project | Contribution | Pull request |
| --- | --- | --- |
| Nacos | Fixed literal backslash handling in default auth searches. Added a Derby regression test and documented the escaping order in English and Chinese. | [alibaba/nacos#16165](https://github.com/alibaba/nacos/pull/16165) |
| Nacos | Fixed locale-sensitive config file type inference for Turkish JVM locales using Locale.ROOT. Added a regression test. | [alibaba/nacos#16174](https://github.com/alibaba/nacos/pull/16174) |
| Nacos | Preserved application-name filtering when exporting configuration through a separately deployed Console. Added a regression test and verified exported ZIP contents. | [alibaba/nacos#16176](https://github.com/alibaba/nacos/pull/16176) |
| Nacos | Fixed batch deregistration of Naming instances that share an IP and port across clusters. Added Java SDK integration cases for explicit and default clusters. | [alibaba/nacos#16190](https://github.com/alibaba/nacos/pull/16190) |
| Nacos | Fixed group wildcard matching in configuration searches from a separately deployed Console. | [alibaba/nacos#16180](https://github.com/alibaba/nacos/pull/16180) |
| Nacos | Applied Naming defaults to built-in DNS lookups. | [alibaba/nacos#16194](https://github.com/alibaba/nacos/pull/16194) |
| Nacos | Restored configuration listener updates after a local failover file was removed. | [alibaba/nacos#16198](https://github.com/alibaba/nacos/pull/16198) |
| Nacos | Preserved the original Naming registrations when the Java client replays them after reconnecting. | [alibaba/nacos#16192](https://github.com/alibaba/nacos/pull/16192) |
| Nacos | Restored configuration tags and description when rolling back to a historical version, including explicitly empty metadata in separate Console deployments. | [alibaba/nacos#16186](https://github.com/alibaba/nacos/pull/16186) |
| CloudEvents Go | Fixed AMQP extension handling so setting an extension to `nil` removes it. | [cloudevents/sdk-go#1401](https://github.com/cloudevents/sdk-go/pull/1401) |
| JetLinks Community | Added support for converting `Timestamp` values in `CommonConfiguration`. | [jetlinks/jetlinks-community#757](https://github.com/jetlinks/jetlinks-community/pull/757) |
| JavaParser | Fixed generic record printing so type parameters appear before the component list. Added regression tests for pretty printing and lexical preservation. | [javaparser/javaparser#5311](https://github.com/javaparser/javaparser/pull/5311) |
