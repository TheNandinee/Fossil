# 🦴 Fossil

**Fossil is an automated archaeology tool for open-source software.** Every week it discovers GitHub repositories that have gone quiet, runs a measurable evidence pipeline over their commit history, contributor patterns, issue responsiveness, and release cadence — and produces a structured verdict explaining exactly why each one stopped evolving.

No opinions. No AI guessing. Every conclusion traces back to a number.

![autopsies](https://img.shields.io/badge/autopsies-106-blue)
![updated](https://img.shields.io/badge/updated-2026_12_07-green)
[![Weekly Excavation](https://github.com/TheNandinee/Fossil/actions/workflows/weekly.yml/badge.svg)](https://github.com/TheNandinee/Fossil/actions/workflows/weekly.yml)

## 🔬 How it works

Each repository goes through a four-stage pipeline:

1. **Discovery** — GitHub search for inactive public repos above a star threshold
2. **Collection** — commits, issues, contributors, and releases pulled via the API
3. **Analysis** — pure, deterministic analyzers emit structured `Evidence` objects
4. **Classification** — a weighted death score and a cause from a controlled taxonomy

All data is stored as plain JSON. Every report is reproducible from disk alone.

## 🤝 Contributing

Want to excavate your own repositories or improve Fossil? Contributions are welcome.

### Run locally

```bash
git clone https://github.com/TheNandinee/Fossil.git
cd Fossil

uv sync
echo "GITHUB_TOKEN=ghp_yourtoken" > .env

uv run fossil excavate --limit 5
```

### Run the GitHub Action

The **Weekly Excavation** workflow can be triggered manually by repository maintainers.

If you've forked Fossil, enable GitHub Actions in your fork and trigger:

**Actions → Weekly Excavation → Run workflow**

### Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Open a Pull Request.

Bug fixes, new excavation strategies, provider integrations, performance improvements, and documentation updates are all welcome.


## 🕳️ Excavations

| # | Repository | Cause | Death score |
| ---: | --- | --- | ---: |
| 1 | [adams549659584/go-proxy-bingai](reports/repositories/adams549659584__go-proxy-bingai.md) | `bus_factor_collapse` | 1.00 |
| 2 | [fengdu78/Data-Science-Notes](reports/repositories/fengdu78__Data-Science-Notes.md) | `bus_factor_collapse` | 1.00 |
| 3 | [tangyudi/Ai-Learn](reports/repositories/tangyudi__Ai-Learn.md) | `bus_factor_collapse` | 1.00 |
| 4 | [bailicangdu/node-elm](reports/repositories/bailicangdu__node-elm.md) | `bus_factor_collapse` | 1.00 |
| 5 | [unknwon/go-fundamental-programming](reports/repositories/unknwon__go-fundamental-programming.md) | `bus_factor_collapse` | 1.00 |
| 6 | [lawlite19/MachineLearning_Python](reports/repositories/lawlite19__MachineLearning_Python.md) | `bus_factor_collapse` | 1.00 |
| 7 | [MorvanZhou/tutorials](reports/repositories/MorvanZhou__tutorials.md) | `bus_factor_collapse` | 1.00 |
| 8 | [xuchengsheng/spring-reading](reports/repositories/xuchengsheng__spring-reading.md) | `bus_factor_collapse` | 1.00 |
| 9 | [alyssaxuu/flowy](reports/repositories/alyssaxuu__flowy.md) | `bus_factor_collapse` | 0.99 |
| 10 | [donnemartin/gitsome](reports/repositories/donnemartin__gitsome.md) | `bus_factor_collapse` | 0.99 |
| 11 | [haltu/muuri](reports/repositories/haltu__muuri.md) | `bus_factor_collapse` | 0.99 |
| 12 | [coder2gwy/coder2gwy](reports/repositories/coder2gwy__coder2gwy.md) | `bus_factor_collapse` | 0.99 |
| 13 | [judasn/Linux-Tutorial](reports/repositories/judasn__Linux-Tutorial.md) | `bus_factor_collapse` | 0.98 |
| 14 | [forkingdog/UITableView-FDTemplateLayoutCell](reports/repositories/forkingdog__UITableView-FDTemplateLayoutCell.md) | `bus_factor_collapse` | 0.97 |
| 15 | [fastai/numerical-linear-algebra](reports/repositories/fastai__numerical-linear-algebra.md) | `bus_factor_collapse` | 0.97 |
| 16 | [wong2/chatgpt-google-extension](reports/repositories/wong2__chatgpt-google-extension.md) | `bus_factor_collapse` | 0.97 |
| 17 | [bxcodec/go-clean-arch](reports/repositories/bxcodec__go-clean-arch.md) | `maintainer_abandonment` | 0.97 |
| 18 | [vahidk/EffectiveTensorflow](reports/repositories/vahidk__EffectiveTensorflow.md) | `bus_factor_collapse` | 0.96 |
| 19 | [sxei/chrome-plugin-demo](reports/repositories/sxei__chrome-plugin-demo.md) | `bus_factor_collapse` | 0.96 |
| 20 | [jwagner/smartcrop.js](reports/repositories/jwagner__smartcrop.js.md) | `maintainer_abandonment` | 0.96 |
| 21 | [pxb1988/dex2jar](reports/repositories/pxb1988__dex2jar.md) | `bus_factor_collapse` | 0.96 |
| 22 | [zalmoxisus/redux-devtools-extension](reports/repositories/zalmoxisus__redux-devtools-extension.md) | `maintainer_abandonment` | 0.96 |
| 23 | [ttroy50/cmake-examples](reports/repositories/ttroy50__cmake-examples.md) | `maintainer_abandonment` | 0.95 |
| 24 | [answershuto/learnVue](reports/repositories/answershuto__learnVue.md) | `maintainer_abandonment` | 0.95 |
| 25 | [httpie/http-prompt](reports/repositories/httpie__http-prompt.md) | `maintainer_abandonment` | 0.94 |
| 26 | [jorgef/engineeringladders](reports/repositories/jorgef__engineeringladders.md) | `maintainer_abandonment` | 0.94 |
| 27 | [fighting41love/funNLP](reports/repositories/fighting41love__funNLP.md) | `maintainer_abandonment` | 0.94 |
| 28 | [kkroening/ffmpeg-python](reports/repositories/kkroening__ffmpeg-python.md) | `maintainer_abandonment` | 0.94 |
| 29 | [xingshaocheng/architect-awesome](reports/repositories/xingshaocheng__architect-awesome.md) | `maintainer_abandonment` | 0.94 |
| 30 | [oblador/react-native-animatable](reports/repositories/oblador__react-native-animatable.md) | `maintainer_abandonment` | 0.94 |
| 31 | [PatrickJS/angular-webpack-starter](reports/repositories/PatrickJS__angular-webpack-starter.md) | `maintainer_abandonment` | 0.94 |
| 32 | [datastacktv/data-engineer-roadmap](reports/repositories/datastacktv__data-engineer-roadmap.md) | `maintainer_abandonment` | 0.94 |
| 33 | [gao-sun/eul](reports/repositories/gao-sun__eul.md) | `maintainer_abandonment` | 0.93 |
| 34 | [gnab/remark](reports/repositories/gnab__remark.md) | `maintainer_abandonment` | 0.93 |
| 35 | [gridsome/gridsome](reports/repositories/gridsome__gridsome.md) | `maintainer_abandonment` | 0.93 |
| 36 | [yandex/gixy](reports/repositories/yandex__gixy.md) | `maintainer_abandonment` | 0.93 |
| 37 | [zalandoresearch/fashion-mnist](reports/repositories/zalandoresearch__fashion-mnist.md) | `maintainer_abandonment` | 0.93 |
| 38 | [dangrossman/daterangepicker](reports/repositories/dangrossman__daterangepicker.md) | `maintainer_abandonment` | 0.93 |
| 39 | [babun/babun](reports/repositories/babun__babun.md) | `maintainer_abandonment` | 0.92 |
| 40 | [TeamStuQ/skill-map](reports/repositories/TeamStuQ__skill-map.md) | `maintainer_abandonment` | 0.92 |
| 41 | [MorvanZhou/PyTorch-Tutorial](reports/repositories/MorvanZhou__PyTorch-Tutorial.md) | `maintainer_abandonment` | 0.92 |
| 42 | [karpathy/minbpe](reports/repositories/karpathy__minbpe.md) | `maintainer_abandonment` | 0.92 |
| 43 | [skeeto/endlessh](reports/repositories/skeeto__endlessh.md) | `maintainer_abandonment` | 0.92 |
| 44 | [xgrommx/awesome-redux](reports/repositories/xgrommx__awesome-redux.md) | `maintainer_abandonment` | 0.92 |
| 45 | [mozilla/TTS](reports/repositories/mozilla__TTS.md) | `maintainer_abandonment` | 0.91 |
| 46 | [aalhour/awesome-compilers](reports/repositories/aalhour__awesome-compilers.md) | `maintainer_abandonment` | 0.91 |
| 47 | [GrowingGit/GitHub-Chinese-Top-Charts](reports/repositories/GrowingGit__GitHub-Chinese-Top-Charts.md) | `bus_factor_collapse` | 0.91 |
| 48 | [francistao/LearningNotes](reports/repositories/francistao__LearningNotes.md) | `maintainer_abandonment` | 0.91 |
| 49 | [paascloud/paascloud-master](reports/repositories/paascloud__paascloud-master.md) | `maintainer_abandonment` | 0.91 |
| 50 | [dennybritz/reinforcement-learning](reports/repositories/dennybritz__reinforcement-learning.md) | `maintainer_abandonment` | 0.90 |
| 51 | [justjavac/free-programming-books-zh_CN](reports/repositories/justjavac__free-programming-books-zh_CN.md) | `maintainer_abandonment` | 0.90 |
| 52 | [Bigkoo/Android-PickerView](reports/repositories/Bigkoo__Android-PickerView.md) | `maintainer_abandonment` | 0.90 |
| 53 | [michalsnik/aos](reports/repositories/michalsnik__aos.md) | `maintainer_abandonment` | 0.90 |
| 54 | [zai-org/ChatGLM2-6B](reports/repositories/zai-org__ChatGLM2-6B.md) | `maintainer_abandonment` | 0.90 |
| 55 | [Mortennn/Dozer](reports/repositories/Mortennn__Dozer.md) | `maintainer_abandonment` | 0.90 |
| 56 | [chenglou/react-motion](reports/repositories/chenglou__react-motion.md) | `maintainer_abandonment` | 0.89 |
| 57 | [chiraggude/awesome-laravel](reports/repositories/chiraggude__awesome-laravel.md) | `maintainer_abandonment` | 0.89 |
| 58 | [nvbn/thefuck](reports/repositories/nvbn__thefuck.md) | `maintainer_abandonment` | 0.89 |
| 59 | [jfeinstein10/SlidingMenu](reports/repositories/jfeinstein10__SlidingMenu.md) | `maintainer_abandonment` | 0.87 |
| 60 | [microsoft/Bringing-Old-Photos-Back-to-Life](reports/repositories/microsoft__Bringing-Old-Photos-Back-to-Life.md) | `maintainer_abandonment` | 0.87 |
| 61 | [eligrey/FileSaver.js](reports/repositories/eligrey__FileSaver.js.md) | `maintainer_abandonment` | 0.87 |
| 62 | [PanJiaChen/vue-element-admin](reports/repositories/PanJiaChen__vue-element-admin.md) | `maintainer_abandonment` | 0.87 |
| 63 | [CoderMJLee/MJExtension](reports/repositories/CoderMJLee__MJExtension.md) | `maintainer_abandonment` | 0.86 |
| 64 | [acdlite/react-fiber-architecture](reports/repositories/acdlite__react-fiber-architecture.md) | `maintainer_abandonment` | 0.86 |
| 65 | [karpathy/char-rnn](reports/repositories/karpathy__char-rnn.md) | `maintainer_abandonment` | 0.86 |
| 66 | [bendc/frontend-guidelines](reports/repositories/bendc__frontend-guidelines.md) | `maintainer_abandonment` | 0.86 |
| 67 | [necolas/normalize.css](reports/repositories/necolas__normalize.css.md) | `maintainer_abandonment` | 0.85 |
| 68 | [CodeByZach/pace](reports/repositories/CodeByZach__pace.md) | `maintainer_abandonment` | 0.85 |
| 69 | [prakhar1989/awesome-courses](reports/repositories/prakhar1989__awesome-courses.md) | `maintainer_abandonment` | 0.85 |
| 70 | [pytube/pytube](reports/repositories/pytube__pytube.md) | `maintainer_abandonment` | 0.85 |
| 71 | [StartBootstrap/startbootstrap-sb-admin-2](reports/repositories/StartBootstrap__startbootstrap-sb-admin-2.md) | `maintainer_abandonment` | 0.84 |
| 72 | [ryanmcdermott/clean-code-javascript](reports/repositories/ryanmcdermott__clean-code-javascript.md) | `maintainer_abandonment` | 0.84 |
| 73 | [lengstrom/fast-style-transfer](reports/repositories/lengstrom__fast-style-transfer.md) | `maintainer_abandonment` | 0.84 |
| 74 | [YMFE/yapi](reports/repositories/YMFE__yapi.md) | `maintainer_abandonment` | 0.83 |
| 75 | [jhu-ep-coursera/fullstack-course4](reports/repositories/jhu-ep-coursera__fullstack-course4.md) | `maintainer_abandonment` | 0.83 |
| 76 | [nostalgic-css/NES.css](reports/repositories/nostalgic-css__NES.css.md) | `maintainer_abandonment` | 0.83 |
| 77 | [tiimgreen/github-cheat-sheet](reports/repositories/tiimgreen__github-cheat-sheet.md) | `maintainer_abandonment` | 0.82 |
| 78 | [twitter/twemproxy](reports/repositories/twitter__twemproxy.md) | `maintainer_abandonment` | 0.82 |
| 79 | [evilstreak/markdown-js](reports/repositories/evilstreak__markdown-js.md) | `maintainer_abandonment` | 0.82 |
| 80 | [tmux-plugins/tmux-resurrect](reports/repositories/tmux-plugins__tmux-resurrect.md) | `maintainer_abandonment` | 0.82 |
| 81 | [TypeStrong/ts-node](reports/repositories/TypeStrong__ts-node.md) | `maintainer_abandonment` | 0.82 |
| 82 | [gaearon/react-hot-loader](reports/repositories/gaearon__react-hot-loader.md) | `maintainer_abandonment` | 0.82 |
| 83 | [seemoo-lab/openhaystack](reports/repositories/seemoo-lab__openhaystack.md) | `maintainer_abandonment` | 0.81 |
| 84 | [jlevy/the-art-of-command-line](reports/repositories/jlevy__the-art-of-command-line.md) | `maintainer_abandonment` | 0.81 |
| 85 | [animate-css/animate.css](reports/repositories/animate-css__animate.css.md) | `maintainer_abandonment` | 0.80 |
| 86 | [scutan90/DeepLearning-500-questions](reports/repositories/scutan90__DeepLearning-500-questions.md) | `maintainer_abandonment` | 0.80 |
| 87 | [Tencent/secguide](reports/repositories/Tencent__secguide.md) | `maintainer_abandonment` | 0.79 |
| 88 | [getumbrel/llama-gpt](reports/repositories/getumbrel__llama-gpt.md) | `maintainer_abandonment` | 0.78 |
| 89 | [visionmedia/page.js](reports/repositories/visionmedia__page.js.md) | `maintainer_abandonment` | 0.77 |
| 90 | [fudan-generative-vision/hallo](reports/repositories/fudan-generative-vision__hallo.md) | `maintainer_abandonment` | 0.77 |
| 91 | [houzi3/StatusBarUtil](reports/repositories/houzi3__StatusBarUtil.md) | `maintainer_abandonment` | 0.77 |
| 92 | [pingcap/talent-plan](reports/repositories/pingcap__talent-plan.md) | `maintainer_abandonment` | 0.77 |
| 93 | [alexanderepstein/Bash-Snippets](reports/repositories/alexanderepstein__Bash-Snippets.md) | `maintainer_abandonment` | 0.77 |
| 94 | [futurice/ios-good-practices](reports/repositories/futurice__ios-good-practices.md) | `maintainer_abandonment` | 0.76 |
| 95 | [CompVis/stable-diffusion](reports/repositories/CompVis__stable-diffusion.md) | `maintainer_abandonment` | 0.76 |
| 96 | [rt2zz/redux-persist](reports/repositories/rt2zz__redux-persist.md) | `maintainer_abandonment` | 0.76 |
| 97 | [open-mmlab/mmsegmentation](reports/repositories/open-mmlab__mmsegmentation.md) | `maintainer_abandonment` | 0.75 |
| 98 | [travis-ci/travis-ci](reports/repositories/travis-ci__travis-ci.md) | `maintainer_abandonment` | 0.74 |
| 99 | [bnb/awesome-hyper](reports/repositories/bnb__awesome-hyper.md) | `maintainer_abandonment` | 0.74 |
| 100 | [resume/resume.github.com](reports/repositories/resume__resume.github.com.md) | `maintainer_abandonment` | 0.72 |
| 101 | [jamiebuilds/itsy-bitsy-data-structures](reports/repositories/jamiebuilds__itsy-bitsy-data-structures.md) | `maintainer_abandonment` | 0.72 |
| 102 | [react/create-react-app](reports/repositories/react__create-react-app.md) | `maintainer_abandonment` | 0.64 |
| 103 | [Rudrabha/Wav2Lip](reports/repositories/Rudrabha__Wav2Lip.md) | `dormant` | 0.52 |
| 104 | [ByteByteGoHq/system-design-101](reports/repositories/ByteByteGoHq__system-design-101.md) | `dormant` | 0.51 |
| 105 | [deepseek-ai/DeepSeek-R1](reports/repositories/deepseek-ai__DeepSeek-R1.md) | `dormant` | 0.45 |
| 106 | [anthropics/courses](reports/repositories/anthropics__courses.md) | `dormant` | 0.36 |

## ⚰️ Most common causes of death

- `maintainer_abandonment`: 82
- `bus_factor_collapse`: 20
- `dormant`: 4

**Total projects excavated: 106**


## 🤖 Automation

This README and every report are regenerated automatically by GitHub Actions. No human writes these conclusions; each one traces back to measurable repository signals.

