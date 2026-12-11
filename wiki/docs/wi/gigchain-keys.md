# GigChain Keys

<ImageZoom src="https://github.com/xDarkzx/GigChain-Keys/raw/main/docs/images/edit.png" />

https://github.com/xDarkzx/GigChain-Keys

GigChain Keys — это хост VST3 для живых выступлений клавишников. Позволяет играть на VST3 инструментах вживую с использованием сетлистов, разделений клавиатуры и слоев, аккордовых таблиц, луп-станции и режима репетиции.

## Сборка пакета

1. Скачать исходники:

```bash
cd ~/RPM/SOURCES
wget https://github.com/xDarkzx/GigChain-Keys/archive/refs/tags/v0.13.0.tar.gz -O gigchain-keys-0.13.0.tar.gz
```

2. Создать SPEC-файл ~/RPM/SPECS/gigchain-keys.spec

```rpm-spec

```

3. Установить сборочные зависимости:

```bash

```

4. Произвести сборку:

```bash
rpmbuild -ba ~/RPM/SPECS/gigchain-keys.spec
```