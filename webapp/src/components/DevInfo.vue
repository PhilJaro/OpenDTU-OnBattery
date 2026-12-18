<template>
    <BootstrapAlert :show="!devInfoList.valid_data">
        <h4 class="alert-heading"><BIconInfoSquare class="fs-2" />&nbsp;{{ $t('devinfo.NoInfo') }}</h4>
        {{ $t('devinfo.NoInfoLong') }}
    </BootstrapAlert>
    <table v-if="devInfoList.valid_data" class="table table-hover">
        <tbody>
            <tr>
                <td>{{ $t('devinfo.Serial') }}</td>
                <td>{{ devInfoList.serial }}</td>
            </tr>
            <tr>
                <td>{{ $t('devinfo.ProdYear') }}</td>
                <td>{{ productionYear() }}</td>
            </tr>
            <tr>
                <td>{{ $t('devinfo.ProdWeek') }}</td>
                <td>{{ productionWeek() }}</td>
            </tr>
            <tr>
                <td>{{ $t('devinfo.Model') }}</td>
                <td v-if="devInfoList.hw_model_name != ''">{{ devInfoList.hw_model_name }}</td>
                <td v-else v-html="$t('devinfo.UnknownModel')"></td>
            </tr>
            <tr>
                <td>{{ $t('devinfo.DetectedMaxPower') }}</td>
                <td>{{ $n(devInfoList.max_power, 'decimal') }} W</td>
            </tr>
            <tr>
                <td>{{ $t('devinfo.BootloaderVersion') }}</td>
                <td>{{ formatVersion(devInfoList.fw_bootloader_version) }}</td>
            </tr>
            <tr>
                <td>{{ $t('devinfo.FirmwareVersion') }}</td>
                <td>{{ formatVersion(devInfoList.fw_build_version) }}</td>
            </tr>
            <tr>
                <td>{{ $t('devinfo.FirmwareBuildDate') }}</td>
                <td>{{ devInfoList.fw_build_datetime }}</td>
            </tr>
            <tr>
                <td>{{ $t('devinfo.HardwarePartNumber') }}</td>
                <td>{{ devInfoList.hw_part_number }}</td>
            </tr>
            <tr>
                <td>{{ $t('devinfo.HardwareVersion') }}</td>
                <td>{{ devInfoList.hw_version }}</td>
            </tr>
            <tr>
                <td>{{ $t('devinfo.SupportsPowerDistributionLogic') }}</td>
                <td>
                    <StatusBadge :status="devInfoList.pdl_supported" true_text="devinfo.Yes" false_text="devinfo.No" />
                </td>
            </tr>
            <tr v-if="devInfoList.rf_valid_data">
                <td>{{ $t('devinfo.RfHardwareVersion') }}</td>
                <td>{{ devInfoList.rf_hw_version }}</td>
            </tr>
            <tr v-if="devInfoList.rf_valid_data">
                <td>{{ $t('devinfo.RfFirmwareVersion') }}</td>
                <td>{{ devInfoList.rf_fw_version }}</td>
            </tr>
            <template v-if="devInfoList.rf_target_frequency">
                <tr>
                    <td>{{ $t('devinfo.CmtModule') }}</td>
                    <td>{{ devInfoList.rf_valid_data ? devInfoList.rf_module_line : '—' }}</td>
                </tr>
                <tr>
                    <td>{{ $t('devinfo.CmtTarget') }}</td>
                    <td>{{ mhz(devInfoList.rf_target_frequency) }}</td>
                </tr>
                <tr>
                    <td>{{ $t('devinfo.CmtLearned') }}</td>
                    <td>{{ mhz(devInfoList.rf_cmt_frequency) }}</td>
                </tr>
                <tr>
                    <td>{{ $t('devinfo.CmtOffset') }}</td>
                    <td>{{ offset }}</td>
                </tr>
                <tr>
                    <td>{{ $t('devinfo.CmtRecovery') }}</td>
                    <td><span class="badge" :class="radioStatus.color">{{ $t(radioStatus.label) }}</span></td>
                </tr>
                <tr>
                    <td>{{ $t('devinfo.CmtCount') }}</td>
                    <td>{{ devInfoList.rf_recovery_count }}</td>
                </tr>
                <tr>
                    <td>{{ $t('devinfo.CmtLast') }}</td>
                    <td>{{ lastRecovery }}</td>
                </tr>
            </template>
        </tbody>
    </table>
</template>

<script lang="ts">
import BootstrapAlert from '@/components/BootstrapAlert.vue';
import type { DevInfoStatus } from '@/types/DevInfoStatus';
import StatusBadge from '@/components/StatusBadge.vue';
import { BIconInfoSquare } from 'bootstrap-icons-vue';
import { defineComponent, type PropType } from 'vue';

export default defineComponent({
    components: {
        BootstrapAlert,
        BIconInfoSquare,
        StatusBadge,
    },
    props: {
        devInfoList: { type: Object as PropType<DevInfoStatus>, required: true },
    },
    methods: {
        mhz(hz: number) {
            if (!hz) return '—';
            const options = { minimumFractionDigits: 2, maximumFractionDigits: 3 };
            return (hz / 1e6).toLocaleString(this.$i18n.locale, options) + ' MHz';
        },
    },
    computed: {
        offset() {
            const { rf_cmt_frequency: learned, rf_target_frequency: target } = this.devInfoList;
            if (!learned || !target) return '—';
            const delta = (learned - target) / 1000;
            return (delta > 0 ? '+' : '') + delta.toLocaleString(this.$i18n.locale) + ' kHz';
        },
        radioStatus() {
            const info = this.devInfoList;
            if (info.rf_searching) return { label: 'devinfo.CmtSearching', color: 'text-bg-warning' };
            if (!info.rf_reachable) return { label: 'devinfo.CmtOffline', color: 'text-bg-secondary' };
            if (info.rf_cmt_frequency) return { label: 'devinfo.CmtAlternate', color: 'text-bg-info' };
            return { label: 'devinfo.CmtNormal', color: 'text-bg-success' };
        },
        lastRecovery() {
            const epoch = this.devInfoList.rf_last_recovery;
            return epoch ? new Date(epoch * 1000).toLocaleString(this.$i18n.locale) : '—';
        },
        formatVersion() {
            return (value: number) => {
                const version_major = Math.floor(value / 10000);
                const version_minor = Math.floor((value - version_major * 10000) / 100);
                const version_patch = Math.floor(value - version_major * 10000 - version_minor * 100);
                return version_major + '.' + version_minor + '.' + version_patch;
            };
        },
        productionYear() {
            return () => {
                return ((parseInt(this.devInfoList.serial, 16) >> (7 * 4)) & 0xf) + 2014;
            };
        },
        productionWeek() {
            return () => {
                return ((parseInt(this.devInfoList.serial, 16) >> (5 * 4)) & 0xff).toString(16);
            };
        },
    },
});
</script>
