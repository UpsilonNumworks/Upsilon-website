<template>
  <div id="releases">
    <div class="releases-table-wrapper">
      <h1>{{ t('releases.name') }}</h1>
      <div class="generic-page release-table">
        <p>{{ t('releases.version') }} 1.2.0 (2026-12-02, 46ae08)</p>
        <div>
          <ReleaseItem changeType="new">NWA support</ReleaseItem>
          <ReleaseItem changeType="new">N0115 support</ReleaseItem>
          <ReleaseItem changeType="new">Double - in calculation app input field is now replaced by `ans-`</ReleaseItem>
          <ReleaseItem changeType="chg">Improved memory usage (65KB of storage, 85KB of Python heap, more memory for calculation and external apps)</ReleaseItem>
          <ReleaseItem changeType="chg">Upgraded to MicroPython 1.27.0</ReleaseItem>
          <ReleaseItem changeType="chg">Dual boot with all known Epsilon versions (tested up to 26.4.1)</ReleaseItem>
          <ReleaseItem changeType="chg">Replaced (broken) Omega IDE link by Upsilon Workshop on USB screen</ReleaseItem>
          <ReleaseItem changeType="chg">Better font antialiasing</ReleaseItem>
          <ReleaseItem changeType="fix">Fixed atomic info box title color</ReleaseItem>
          <ReleaseItem changeType="fix">Fixed Python Turtle `circle` instruction with a negative angle</ReleaseItem>
          <ReleaseItem changeType="fix">Various bootloader improvements and fixes</ReleaseItem>
          <ReleaseItem changeType="fix">Various stability improvements</ReleaseItem>
          <ReleaseItem changeType="chg">Translations updates</ReleaseItem>
        </div>
        <p>{{ t('releases.version') }} 1.1.2 (2025-10-12, 96077f)</p>
        <div>
          <ReleaseItem changeType="fix">Fix USB on Windows</ReleaseItem>
        </div>
        <p>{{ t('releases.version') }} 1.1.1 (2025-10-02, 696747)</p>
        <div>
          <ReleaseItem changeType="fix">Fix NumWorks website no longer detecting the calculator</ReleaseItem>
        </div>
        <p>{{ t('releases.version') }} 1.1.0 (2025-09-22, 1b9b53)</p>
        <div>
          <ReleaseItem changeType="new">The bootloader now offer to restart Upsilon without erasing storage on crash</ReleaseItem>
          <ReleaseItem changeType="new">Skip bootloader animation by pressing any key</ReleaseItem>
          <ReleaseItem changeType="new">Fast navigation in Home screen using number keys</ReleaseItem>
          <ReleaseItem changeType="new">Improved Atomic app design</ReleaseItem>
          <ReleaseItem changeType="new">Setting to disable Shift + Clear in Python editor</ReleaseItem>
          <ReleaseItem changeType="new">Added `bgcolor` method to the Turtle Python module</ReleaseItem>
          <ReleaseItem changeType="new">Italic font in Python's Kandinsky `draw_string` method</ReleaseItem>
          <ReleaseItem changeType="new">Added factorial to the math toolbox</ReleaseItem>
          <ReleaseItem changeType="new">TI-Nspire support</ReleaseItem>
          <ReleaseItem changeType="fix">Fixed Python hang on negative sleep</ReleaseItem>
          <ReleaseItem changeType="fix">Fixed crash when pressing OK on units additional results</ReleaseItem>
          <ReleaseItem changeType="fix">Fixed crash when pressing Back during boot logo</ReleaseItem>
          <ReleaseItem changeType="fix">Fixed reader bookmark system</ReleaseItem>
          <ReleaseItem changeType="fix">Reduced flash storage usage (fix Khi compatibility)</ReleaseItem>
          <ReleaseItem changeType="fix">Fix NumWorks website no longer detecting the calculator</ReleaseItem>
          <ReleaseItem changeType="chg">Translations updates</ReleaseItem>
          <ReleaseItem changeType="chg">Android simulator improvements</ReleaseItem>
          <ReleaseItem changeType="chg">Bootloader: Reworded unsupported Epsilon version warning</ReleaseItem>
          <ReleaseItem changeType="chg">Bootloader: Tested dual boot up to Epsilon 24.4.0</ReleaseItem>
          <ReleaseItem changeType="fix">Bootloader: Fixed NWA installation on Epsilon</ReleaseItem>
        </div>
        <p>{{ t('releases.version') }} 1.0.1</p>
        <div>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0-1.CyclicXNT') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0-1.NewFont') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0-1.AddItalize') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0-1.ToolboxFontSize') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0-1.ShiftAns') }}</ReleaseItem>
          <ReleaseItem changeType="fix">{{ t('releases.versions.1-0-1.FixShiftedIcon') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0-1.DimInAdditionalsResults') }}</ReleaseItem>
          <ReleaseItem changeType="upd">{{ t('releases.versions.1-0-1.MicroPythonUpgrade') }}</ReleaseItem>
          <ReleaseItem changeType="fix">{{ t('releases.versions.1-0-1.PythonCrash') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0-1.PythonStringsItalics') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0-1.NestedRadicals') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0-1.AddUlab') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0-1.PythonBrightnessControl') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0-1.AddStat') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0-1.AddUrtFunctions') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0-1.AddCharactersUrt') }}</ReleaseItem>
          <ReleaseItem changeType="fix">{{ t('releases.versions.1-0-1.FixBrownColorUrt') }}</ReleaseItem>
          <ReleaseItem changeType="fix">{{ t('releases.versions.1-0-1.FixReaderErrorBack') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0-1.BlockHardwareTests') }}</ReleaseItem>
        </div>
        <p>{{ t('releases.version') }} 1.0 (7a2ee2)</p>
        <div>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.Reader') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.Bootloader') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.Recovery') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.SecondDegree') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.Trash') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.Wallpapers') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.Theme') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.Parameters') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.SumAndSequences') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.Equal') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.NestedRadicals') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.Ulab') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.FStrings') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.Operators') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.Kandinsky') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.ShiftOk') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.FunctionColor') }}</ReleaseItem>
          <ReleaseItem changeType="new">{{ t('releases.versions.1-0.Other') }}</ReleaseItem>
          <ReleaseItem changeType="chg">{{ t('releases.versions.1-0.Scripts') }}</ReleaseItem>
          <ReleaseItem changeType="chg">{{ t('releases.versions.1-0.Storage') }}</ReleaseItem>
          <ReleaseItem changeType="chg">{{ t('releases.versions.1-0.Heap') }}</ReleaseItem>
          <ReleaseItem changeType="chg">{{ t('releases.versions.1-0.Battery') }}</ReleaseItem>
          <ReleaseItem changeType="chg">{{ t('releases.versions.1-0.Apps') }}</ReleaseItem>
          <ReleaseItem changeType="fix">{{ t('releases.versions.1-0.RPN') }}</ReleaseItem>
          <ReleaseItem changeType="fix">{{ t('releases.versions.1-0.Atomic') }}</ReleaseItem>
          <ReleaseItem changeType="fix">{{ t('releases.versions.1-0.Gutter') }}</ReleaseItem>
        </div>
      </div>
    </div>
  </div>
</template>
<script>
import { useI18n } from 'vue-i18n'
import ReleaseItem from '@/components/ReleaseItem.vue'
export default {
  name: 'ReleasesPage',
  components: {
    ReleaseItem
  },
  setup () {
    const { t } = useI18n({
      inheritLocale: true,
      useScope: 'global'
    })
    return { t }
  }
}
</script>

<style scoped>

#releases {
  display: flex;
  justify-content: center;
}
.releases-table-wrapper {
  max-width: 1000px;
  flex: 1;
}
.release-table{
  padding:2em;
}
</style>
