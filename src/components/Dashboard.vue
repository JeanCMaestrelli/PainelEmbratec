<template>
  <v-app-bar app color="primary" dark elevation="4">
    <v-toolbar-title><h3>Integracoes Embratec</h3></v-toolbar-title>

    <v-spacer />

    <h2 :class="['controls-meta', comparisonClass]">{{ daysComparisonLabel }}</h2>

    <v-row class="appbar-controls align-center" no-gutters justify="end">
      <v-col cols="auto" class="pr-2">
        <v-menu
          v-model="menuDataInicial"
          :close-on-content-click="false"
          transition="scale-transition"
          offset-y
          max-width="320"
          min-width="240"
        >
          <template #activator="{ props }">
            <v-text-field
              v-bind="props"
              readonly
              :value="displayDataInicial"
              label="Data inicial"
              dense
              outlined
              :class="['appbar-field', { 'appbar-field--has-value': displayDataInicial, 'v-field--dirty': displayDataInicial }]"
              placeholder="DD/MM/YYYY"
              clearable
              append-inner-icon="mdi-calendar"
              @click:clear="dataInicial = ''"
              @click="menuDataInicial = true"
            />
          </template>

          <v-date-picker
            v-model="dataInicial"
            :max="dataFinal || undefined"
            @update:model-value="menuDataInicial = false"
            color="primary"
            scrollable
          />
        </v-menu>
      </v-col>

      <v-col cols="auto" class="px-2">
        <v-menu
          v-model="menuDataFinal"
          :close-on-content-click="false"
          transition="scale-transition"
          offset-y
          max-width="320"
          min-width="240"
        >
          <template #activator="{ props }">
            <v-text-field
              v-bind="props"
              readonly
              :value="displayDataFinal"
              label="Data final"
              dense
              outlined
              :class="['appbar-field', { 'appbar-field--has-value': displayDataFinal, 'v-field--dirty': displayDataFinal }]"
              placeholder="DD/MM/YYYY"
              clearable
              append-inner-icon="mdi-calendar"
              @click:clear="dataFinal = ''"
              @click="menuDataFinal = true"
            />
          </template>

          <v-date-picker
            v-model="dataFinal"
            :min="dataInicial || undefined"
            @update:model-value="menuDataFinal = false"
            color="primary"
            scrollable
          />
        </v-menu>
      </v-col>

      <v-col cols="auto" class="pl-2">
        <v-btn
          small
          class="buscar-btn-white"
          @click="buscarDados"
          :disabled="loading || !dataInicial || !dataFinal"
        >
          <span class="buscar-label">Buscar</span>
        </v-btn>
      </v-col>
    </v-row>
  </v-app-bar>

  <v-container fluid class="pa-0">
    <v-main class="main-content">
      <v-container fluid class="mt-6">
        <v-row justify="center" class="mt-3">
          <v-col cols="12" md="10" lg="10">
            <v-card class="filters-card pa-3" elevation="6" tile>
              <div class="controls-header mb-2">
                <h3 class="controls-subtitle">Filtros Rapidos</h3>
                <div class="panel-subtitle">Selecione um dia para ver o status das integracoes.</div>
              </div>

              <v-row align="center" no-gutters>
                <v-col cols="12" sm="3" class="px-2">
                  <v-select
                    v-model="diaSelecionado"
                    :items="diasDisponiveis"
                    item-title="label"
                    item-value="value"
                    label="Dia"
                    dense
                    outlined
                    hide-details
                    clearable
                    :menu-props="{ offsetY: true, zIndex: 3000 }"
                    @change="onDiaChange"
                  />
                </v-col>

                <v-col cols="12" sm="4" class="pr-2">
                  <v-text-field
                    v-model="searchQuery"
                    label="Buscar filial"
                    dense
                    outlined
                    hide-details
                    clearable
                  />
                </v-col>

                <v-col cols="12" sm="5" class="pl-2 d-flex justify-end filters-row">
                  <v-btn small :class="['quick-filter', { active: quickFilter === 'all' }]" text @click="setQuickFilter('all')">Todos</v-btn>
                  <v-btn small :class="['quick-filter', { active: quickFilter === 'erro' }]" text @click="setQuickFilter('erro')">Erros</v-btn>
                  <v-btn small :class="['quick-filter', { active: quickFilter === 'nao_integrado' }]" text @click="setQuickFilter('nao_integrado')">Nao integrados</v-btn>
                  <v-btn small :class="['quick-filter', { active: quickFilter === 'ok' }]" text @click="setQuickFilter('ok')">OK</v-btn>
                  <v-btn small text class="clear-btn" @click="clearFilters">Limpar</v-btn>
                </v-col>
              </v-row>
            </v-card>
          </v-col>
        </v-row>

        <v-row justify="center" class="mt-5">
          <v-col cols="12" md="10">
            <v-sheet class="panel-sheet pa-6" elevation="10">
              <div class="panel-header">
                <div class="panel-title">Integracoes</div>
              </div>

              <v-row v-if="loading" class="mb-4">
                <v-col cols="12" sm="6" md="4" lg="3" v-for="n in 4" :key="'sk' + n">
                  <v-skeleton-loader type="card" class="ma-2" />
                </v-col>
              </v-row>

              <v-row v-else class="cards-row no-gutters">
                <v-col
                  v-for="filial in filteredAndSorted"
                  :key="`${filial.codFilial}-${filial.DATAEXEC || filial.dataExec}`"
                  cols="12"
                  sm="6"
                  md="4"
                  lg="3"
                  class="card-col"
                >
                  <v-card
                    class="filial-card"
                    :style="{ backgroundColor: getHexColor(filial.status) }"
                    dark
                    elevation="6"
                    @click="showDetails(filial)"
                  >
                    <v-badge
                      v-if="filial.errorsCount && filial.errorsCount > 0"
                      :content="filial.errorsCount"
                      color="red"
                      class="error-badge"
                    >
                      <v-icon small>mdi-bug</v-icon>
                    </v-badge>

                    <v-card-title class="filial-card-title">
                      <v-chip small class="last-attempt" outlined>
                        {{ filial.nomeFilial }}
                      </v-chip>
                    </v-card-title>

                    <v-card-subtitle class="filial-card-subtitle status-above-title">
                      <div class="filial-card-meta">
                        <v-chip small class="last-attempt" outlined>
                          Codigo Filial: {{ filial.codFilial }}
                        </v-chip>
                      </div>
                      <div class="filial-card-meta">
                        <v-chip small class="last-attempt" outlined>
                          Data Execucao: {{ formatDateForDisplay(filial.DATAEXEC || filial.dataExec || filial.DataExec) || (filial.DATAEXEC || filial.dataExec || filial.DataExec) }}
                        </v-chip>
                      </div>
                    </v-card-subtitle>

                    <v-card-text class="filial-card-text">
                      <div class="filial-card-meta">
                        <v-chip small class="last-attempt" outlined>
                          Dias de Integracao: {{ filial.integrationDaysCount }}
                        </v-chip>
                      </div>
                    </v-card-text>
                  </v-card>
                </v-col>

                <v-col cols="12" v-if="filteredAndSorted.length === 0 && !loading">
                  <v-alert type="info" border="start" colored-border>
                    Nenhuma filial encontrada com os filtros aplicados.
                  </v-alert>
                </v-col>
              </v-row>
            </v-sheet>
          </v-col>
        </v-row>
      </v-container>
    </v-main>

    <v-footer app padless color="primary" dark>
      <v-col class="text-center white--text py-3">
        <div>© {{ new Date().getFullYear() }} SFWI - Painel de Integracoes Embratec</div>
        <div class="text-caption">Versao 1.0 - Dev. Jean C. Maestrelli</div>
      </v-col>
    </v-footer>

    <v-dialog v-model="dialog" max-width="920">
      <v-card class="details-card" elevation="12">
        <v-card-title class="details-title">
          <div>
            <div>Detalhes da Integracao</div>
            <div class="details-subtitle">{{ selectedFilial && selectedFilial.nomeFilial }}</div>
          </div>
          <v-spacer />
          <v-btn icon class="details-close-btn" @click="dialog = false">
            <v-icon size="20" class="details-close-icon">mdi-close</v-icon>
          </v-btn>
        </v-card-title>
        <v-divider />
        <v-card-text class="details-body">
          <v-select
            v-if="modalDateOptions.length"
            v-model="selectedModalDate"
            :items="modalDateOptions"
            item-title="label"
            item-value="value"
            label="Data de integracao"
            dense
            outlined
            hide-details
          >
            <template #item="{ props, item }">
              <v-list-item v-bind="props">
                <template #append>
                  <v-icon v-if="((item && item.raw) ? item.raw.hasError : item && item.hasError)" size="18" color="warning">mdi-bug</v-icon>
                </template>
              </v-list-item>
            </template>

            <template #selection="{ item }">
              <div class="modal-date-selection">
                <span>{{ ((item && item.raw) ? item.raw.label : item && item.label) || "" }}</span>
                <v-icon
                  v-if="((item && item.raw) ? item.raw.hasError : item && item.hasError)"
                  size="16"
                  color="warning"
                  class="ml-1"
                >
                  mdi-bug
                </v-icon>
              </div>
            </template>
          </v-select>

          <div class="details-grid">
            <div class="full-span">
              <div class="details-label">Nome da Filial</div>
              <div class="details-value">{{ selectedFilial && selectedFilial.nomeFilial }}</div>
            </div>
            <div>
              <div class="details-label">Data Execucao</div>
              <div class="details-value">
                {{ formatDateForDisplay(selectedModalRecord && (selectedModalRecord.DATAEXEC || selectedModalRecord.dataExec)) || (selectedModalRecord && (selectedModalRecord.DATAEXEC || selectedModalRecord.dataExec)) }}
              </div>
            </div>
            <div>
              <div class="details-label">Data Integracao</div>
              <div class="details-value">
                {{ formatDateForDisplay(selectedModalRecord && (selectedModalRecord.DATAPARAM || selectedModalRecord.dataParam)) || (selectedModalRecord && (selectedModalRecord.DATAPARAM || selectedModalRecord.dataParam)) }}
              </div>
            </div>
            <div>
              <div class="details-label">Codigo Filial</div>
              <div class="details-value">
                {{ (selectedModalRecord && (selectedModalRecord.codFilial || selectedModalRecord.CODFILIAL)) || (selectedFilial && selectedFilial.codFilial) }}
              </div>
            </div>
            <div>
              <div class="details-label">Status</div>
              <div class="details-value">{{ statusLabel(selectedModalRecord && selectedModalRecord.status) }}</div>
            </div>
          </div>

          <div class="log-panel">
            <div class="log-panel-header">Log de execucao</div>
            <div class="log-content">
              {{ (selectedModalRecord && (selectedModalRecord.log || selectedModalRecord.LOG)) || 'Sem log disponivel' }}
            </div>
          </div>
        </v-card-text>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script>
import axios from "axios";

export default {
  name: "Dashboard",
  data() {
    return {
      dataInicial: "",
      dataFinal: "",
      menuDataInicial: false,
      menuDataFinal: false,
      diaSelecionado: null,
      filiais: [],
      dialog: false,
      selectedFilial: null,
      selectedModalDate: null,
      loading: false,
      searchQuery: "",
      quickFilter: "all"
    };
  },
  computed: {
    filteredAndSorted() {
      if (!this.diaSelecionado) return [];

      const grouped = new Map();

      this.filiais.forEach((f) => {
        const itemIso = this.toIsoDateString(this.parseDateInput(f.DATAEXEC || f.dataExec || f.DataExec));
        if (itemIso !== this.diaSelecionado) return;

        const codFilial = f.codFilial || f.CODFILIAL || f.CodFilial;
        const executionDate = f.DATAEXEC || f.dataExec || f.DataExec;
        const key = `${itemIso}-${codFilial}`;

        if (!grouped.has(key)) {
          grouped.set(key, {
            ...f,
            codFilial,
            dataExec: f.dataExec || f.DATAEXEC || f.DataExec,
            dataParam: f.dataParam || f.DATAPARAM || f.DataParam,
            registros: [],
            integrationDaysCount: 0,
            errorsCount: 0,
            status: f.status || f.Status || "nao_integrado",
            DATAEXEC: executionDate,
          });
        }

        grouped.get(key).registros.push(f);
      });

      let list = Array.from(grouped.values()).map((group) => {
        const statuses = group.registros.map((item) => item.status);
        const hasErro = statuses.includes("erro");
        const hasNaoIntegrado = statuses.includes("nao_integrado");
        const hasOk = statuses.includes("ok");

        const integratedDays = new Set(
          group.registros
            .filter((item) => item.status !== "nao_integrado")
            .map((item) => this.toIsoDateString(this.parseDateInput(item.DATAPARAM || item.dataParam || item.DataParam)))
            .filter((iso) => iso)
        );

        return {
          ...group,
          integrationDaysCount: integratedDays.size,
          errorsCount: group.registros.filter((item) => item.status === "erro").length,
          status: hasErro ? "erro" : hasNaoIntegrado ? "nao_integrado" : hasOk ? "ok" : group.status,
        };
      });

      if (this.quickFilter !== "all") {
        list = list.filter((f) => f.status === this.quickFilter);
      }

      if (this.searchQuery && this.searchQuery.trim() !== "") {
        const q = this.searchQuery.trim().toLowerCase();
        list = list.filter((f) => {
          const nome = String(f.nomeFilial || f.NomeFilial || "").toLowerCase();
          return nome.includes(q);
        });
      }

      return list.sort((a, b) => String(a.nomeFilial || "").localeCompare(String(b.nomeFilial || "")));
    },

    displayDataInicial() {
      return this.formatDateForDisplay(this.dataInicial);
    },

    displayDataFinal() {
      return this.formatDateForDisplay(this.dataFinal);
    },

    diasDisponiveis() {
      const start = this.parseDateInput(this.dataInicial);
      const end = this.parseDateInput(this.dataFinal);
      if (start instanceof Date && !isNaN(start.getTime()) && end instanceof Date && !isNaN(end.getTime())) {
        const days = this.generateDaysRange(start, end);
        return days.map((iso) => ({ label: this.formatDateForDisplay(iso), value: iso }));
      }

      const availableDates = Array.from(
        new Set(
          this.filiais
            .map((item) => this.toIsoDateString(this.parseDateInput(item.DATAEXEC || item.dataExec || item.DataExec)))
            .filter((iso) => iso)
        )
      ).sort();

      return availableDates.map((iso) => ({ label: this.formatDateForDisplay(iso), value: iso }));
    },

    integratedDaysCount() {
      const start = this.parseDateInput(this.dataInicial);
      const end = this.parseDateInput(this.dataFinal);
      const isRange = start instanceof Date && !isNaN(start.getTime()) && end instanceof Date && !isNaN(end.getTime());
      const startIso = isRange ? this.toIsoDateString(start) : null;
      const endIso = isRange ? this.toIsoDateString(end) : null;

      const uniqueDates = new Set(
        this.filiais
          .map((item) => this.toIsoDateString(this.parseDateInput(item.DATAEXEC || item.dataExec || item.DataExec)))
          .filter((iso) => iso && (!isRange || (iso >= startIso && iso <= endIso)))
      );

      return uniqueDates.size;
    },

    comparisonClass() {
      if (this.integratedDaysCount === 0 && this.diasDisponiveis.length === 0) {
        return "";
      }
      return this.integratedDaysCount === this.diasDisponiveis.length ? "comparison-ok" : "comparison-missing";
    },

    daysComparisonLabel() {
      return `${this.diasDisponiveis.length} dias no range • ${this.integratedDaysCount} dias integrados`;
    },

    modalDateOptions() {
      if (!this.selectedFilial) return [];

      const registros = Array.isArray(this.selectedFilial.registros) && this.selectedFilial.registros.length
        ? this.selectedFilial.registros
        : [this.selectedFilial];

      const groupedByDate = new Map();

      registros.forEach((item) => {
        const iso = this.getIntegrationIsoFromRecord(item);
        if (!iso) return;

        const status = String(item.status || item.Status || "").toLowerCase();
        const hasError = status === "erro";

        if (!groupedByDate.has(iso)) {
          groupedByDate.set(iso, { hasError: false });
        }

        if (hasError) {
          groupedByDate.get(iso).hasError = true;
        }
      });

      return Array.from(groupedByDate.entries())
        .sort(([a], [b]) => a.localeCompare(b))
        .map(([iso, meta]) => ({
          value: iso,
          label: this.formatDateForDisplay(iso),
          hasError: meta.hasError,
        }));
    },

    selectedModalRecord() {
      if (!this.selectedFilial) return null;

      const registros = Array.isArray(this.selectedFilial.registros) && this.selectedFilial.registros.length
        ? this.selectedFilial.registros
        : [this.selectedFilial];

      if (this.selectedModalDate) {
        const match = registros.find((item) => this.getIntegrationIsoFromRecord(item) === this.selectedModalDate);
        if (match) return match;
      }

      return registros[0] || null;
    }
  },
  methods: {
    async buscarDados() {
      if (!this.dataInicial || !this.dataFinal) {
        return;
      }

      this.loading = true;

      try {
        const dataInicialApi = this.formatDateForApi(this.dataInicial);
        const dataFinalApi = this.formatDateForApi(this.dataFinal);

        const response = await axios.get("https://localhost:7169/integracao/buscarlogsdata", {
          params: {
            datainicial: dataInicialApi,
            datafinal: dataFinalApi,
            tipo: 1,
            front: "EMBRATEC",
          },
          headers: {
            accept: "text/plain",
            Authorization: `Bearer ${import.meta.env.VITE_API_TOKEN || ''}`,
          },
        });

        const payload = typeof response.data === "string"
          ? (() => {
              try {
                return JSON.parse(response.data);
              } catch (e) {
                console.error("Resposta da API nao esta em JSON valido:", e);
                return [];
              }
            })()
          : response.data;

        const rows = Array.isArray(payload)
          ? payload
          : Array.isArray(payload?.data)
            ? payload.data
            : Array.isArray(payload?.items)
              ? payload.items
              : [];

        this.filiais = rows.map((item) => ({
          ...item,
          codFilial: item.codFilial || item.CODFILIAL || item.CodFilial,
          dataExec: item.dataExec || item.DATAEXEC || item.DataExec,
          dataParam: item.dataParam || item.DATAPARAM || item.DataParam,
          log: item.log || item.LOG || item.Log,
          status: String(item.status || item.Status || "nao_integrado").toLowerCase(),
          nomeFilial: item.nomeFilial || item.NomeFilial,
          DATAEXEC: item.DATAEXEC || item.dataExec || item.DataExec,
          DATAPARAM: item.DATAPARAM || item.dataParam || item.DataParam,
        }));

        let defaultDay = null;
        const availableDays = this.diasDisponiveis.map((d) => d.value);
        if (availableDays.length) {
          for (const day of availableDays) {
            const hasLog = this.filiais.some((f) => {
              const itemIso = this.toIsoDateString(this.parseDateInput(f.DATAEXEC || f.dataExec || f.DataExec));
              return itemIso === day && (f.log || f.LOG);
            });
            if (hasLog) {
              defaultDay = day;
              break;
            }
          }

          if (!defaultDay) {
            const startIso = this.toIsoDateString(this.parseDateInput(this.dataInicial));
            defaultDay = startIso || availableDays[0] || null;
          }
        }

        this.diaSelecionado = defaultDay;
      } catch (error) {
        console.error("Erro ao buscar dados da API:", error);
        this.filiais = [];
        this.diaSelecionado = null;
      } finally {
        const start = this.parseDateInput(this.dataInicial);
        const end = this.parseDateInput(this.dataFinal);

        if (!(start instanceof Date) || isNaN(start.getTime()) || !(end instanceof Date) || isNaN(end.getTime())) {
          this.diaSelecionado = null;
        }

        this.loading = false;
      }
    },

    onDiaChange() {
    },

    showDetails(filial) {
      this.selectedFilial = filial;
      this.selectedModalDate = this.modalDateOptions.length ? this.modalDateOptions[0].value : null;
      this.dialog = true;
    },

    getIntegrationIsoFromRecord(record) {
      return this.toIsoDateString(this.parseDateInput(record && (record.DATAPARAM || record.dataParam || record.DataParam)));
    },

    statusLabel(status) {
      if (status === "ok") return "Integracao OK";
      if (status === "erro") return "Erro na integracao";
      return "Nao integrado";
    },

    getHexColor(status) {
      if (status === "ok") return "#2e7d32";
      if (status === "erro") return "#c62828";
      return "#f9a825";
    },

    setQuickFilter(filter) {
      this.quickFilter = filter;
    },

    clearFilters() {
      this.searchQuery = "";
      this.quickFilter = "all";
      this.diaSelecionado = null;
      this.filiais = [];
    },

    formatDateForDisplay(value) {
      if (!value) return "";
      const date = this.parseDateInput(value);
      if (!date) return "";
      return date.toLocaleDateString("pt-BR");
    },

    formatDateForApi(value) {
      const date = this.parseDateInput(value);
      if (!date || isNaN(date.getTime())) return "";
      const dd = String(date.getDate()).padStart(2, "0");
      const mm = String(date.getMonth() + 1).padStart(2, "0");
      const yyyy = String(date.getFullYear());
      return `${dd}/${mm}/${yyyy}`;
    },

    parseDateInput(value) {
      if (!value) return null;
      const stringValue = String(value);

      if (stringValue.includes("T")) {
        const isoDate = new Date(stringValue);
        if (!isNaN(isoDate.getTime())) return isoDate;
      }

      if (stringValue.includes("/")) {
        const [rawDatePart] = stringValue.split(" ");
        const [dd, mm, yy] = rawDatePart.split("/");
        if (!dd || !mm || !yy) return null;
        const year = yy.length === 2 ? `20${yy}` : yy;
        return new Date(Number(year), Number(mm) - 1, Number(dd));
      }

      const dashParts = stringValue.split("-");
      if (dashParts.length === 3) {
        const [year, month, dayWithTime] = dashParts;
        const day = String(dayWithTime).split("T")[0];
        if (!year || !month || !day) return null;
        return new Date(Number(year), Number(month) - 1, Number(day));
      }

      return new Date(value);
    },

    toIsoDateString(date) {
      if (!(date instanceof Date) || isNaN(date.getTime())) return "";
      const yyyy = date.getFullYear();
      const mm = String(date.getMonth() + 1).padStart(2, "0");
      const dd = String(date.getDate()).padStart(2, "0");
      return `${yyyy}-${mm}-${dd}`;
    },

    generateDaysRange(startDate, endDate) {
      const days = [];
      if (!(startDate instanceof Date) || isNaN(startDate.getTime())) return days;
      if (!(endDate instanceof Date) || isNaN(endDate.getTime())) return days;

      const current = new Date(startDate.getTime());
      while (current <= endDate) {
        days.push(this.toIsoDateString(current));
        current.setDate(current.getDate() + 1);
      }
      return days;
    },

    mockDadosOracle() {
      return [
        {
          ID: 57178,
          CODCOLIGADA: 20,
          CODFILIAL: 184,
          TIPO: 1,
          FRONT: "EMBRATEC",
          DATAEXEC: "24/06/26",
          LOG: "Erro ao gerar token!",
          DATAPARAM: "21/06/26",
          DATAPARAM2: "21/06/26",
          RECCREATEDBY: "INTEGRADOR",
          RECCREATEDON: "24/06/26",
          RECMODIFIEDBY: "INTEGRADOR",
          RECMODIFIEDON: "24/06/26",
          ERRO: 1,
          status: "ok",
          nomeFilial: "Curitiba",
        },
        {
          ID: 57181,
          CODCOLIGADA: 20,
          CODFILIAL: 184,
          TIPO: 1,
          FRONT: "EMBRATEC",
          DATAEXEC: "24/06/26",
          LOG: "Erro ao gerar token!",
          DATAPARAM: "22/06/26",
          DATAPARAM2: "22/06/26",
          RECCREATEDBY: "INTEGRADOR",
          RECCREATEDON: "24/06/26",
          RECMODIFIEDBY: "INTEGRADOR",
          RECMODIFIEDON: "24/06/26",
          ERRO: 1,
          status: "erro",
          nomeFilial: "Curitiba",
        },
        {
          ID: 57182,
          CODCOLIGADA: 20,
          CODFILIAL: 184,
          TIPO: 1,
          FRONT: "EMBRATEC",
          DATAEXEC: "24/06/26",
          LOG: "Erro ao gerar token!",
          DATAPARAM: "23/06/26",
          DATAPARAM2: "23/06/26",
          RECCREATEDBY: "INTEGRADOR",
          RECCREATEDON: "24/06/26",
          RECMODIFIEDBY: "INTEGRADOR",
          RECMODIFIEDON: "24/06/26",
          ERRO: 1,
          status: "ok",
          nomeFilial: "Curitiba",
        },
        {
          ID: 57179,
          CODCOLIGADA: 20,
          CODFILIAL: 210,
          TIPO: 1,
          FRONT: "EMBRATEC",
          DATAEXEC: "24/06/26",
          LOG: "Integracao concluida com sucesso",
          DATAPARAM: "21/06/26",
          DATAPARAM2: "21/06/26",
          RECCREATEDBY: "INTEGRADOR",
          RECCREATEDON: "24/06/26",
          RECMODIFIEDBY: "INTEGRADOR",
          RECMODIFIEDON: "24/06/26",
          ERRO: 0,
          status: "ok",
          nomeFilial: "Sao Paulo",
        },
        {
          ID: 57180,
          CODCOLIGADA: 20,
          CODFILIAL: 92,
          TIPO: 1,
          FRONT: "EMBRATEC",
          DATAEXEC: "24/06/26",
          LOG: "Filial nao integrou",
          DATAPARAM: "21/06/26",
          DATAPARAM2: "21/06/26",
          RECCREATEDBY: "INTEGRADOR",
          RECCREATEDON: "24/06/26",
          RECMODIFIEDBY: "INTEGRADOR",
          RECMODIFIEDON: "24/06/26",
          ERRO: 0,
          status: "nao_integrado",
          nomeFilial: "Rio de Janeiro",
        },
        {
          ID: 57181,
          CODCOLIGADA: 20,
          CODFILIAL: 300,
          TIPO: 1,
          FRONT: "EMBRATEC",
          DATAEXEC: "24/06/26",
          LOG: "Integracao concluida com sucesso",
          DATAPARAM: "21/06/26",
          DATAPARAM2: "21/06/26",
          RECCREATEDBY: "INTEGRADOR",
          RECCREATEDON: "24/06/26",
          RECMODIFIEDBY: "INTEGRADOR",
          RECMODIFIEDON: "24/06/26",
          ERRO: 0,
          status: "ok",
          nomeFilial: "Porto Alegre",
        },
      ];
    },
  }
};
</script>

<style scoped>
.main-content {
  min-height: calc(100vh - 50px);
  display: flex;
  flex-direction: column;
  padding-bottom: 50px;
  box-sizing: border-box;
}

.appbar-controls {
  align-items: center;
  gap: 12px;
  height: 100%;
}

.appbar-controls .v-col {
  display: flex;
  align-items: center;
}

.v-app-bar {
  min-height: 72px;
  align-items: center;
  padding-top: 0.4rem;
  padding-bottom: 0.6rem;
}

.appbar-field {
  min-width: 230px;
  max-width: 280px;
  margin-bottom: 0;
}

.appbar-field .v-field__control {
  min-height: 50px;
  padding-top: 10px;
  padding-bottom: 6px;
}

.appbar-field .v-field__label {
  top: 6px;
}

.appbar-field .v-field--dirty .v-field__label,
.appbar-field .v-field--active .v-field__label,
.appbar-field.appbar-field--has-value .v-field__label,
.appbar-field.v-field--dirty .v-field__label,
.appbar-field.v-field--active .v-field__label {
  transform: translate3d(0, -14px, 0) scale(0.75) !important;
}

.buscar-btn-white {
  background-color: #ffffff;
  color: #1e88e5;
  border: 1px solid rgba(255,255,255,0.35);
  text-transform: none;
  margin-right: 16px;
}

.buscar-btn-white:hover {
  background-color: rgba(255,255,255,0.9);
}

.controls-meta {
  font-size: 1.25rem;
  font-weight: 600;
  color: rgba(255,255,255,0.95);
  margin-top: 4px;
  margin-bottom: 0;
}

.filters-card {
  width: 100%;
  border-radius: 10px;
  background: rgba(255,255,255,0.92);
  box-shadow: 0 8px 18px rgba(16,24,40,0.10);
  font-size: 0.95rem;
}

.panel-sheet {
  background: rgba(255,255,255,0.92);
  border: 1px solid rgba(0,0,0,0.05);
  border-radius: 10px;
  box-shadow: 0 8px 18px rgba(16,24,40,0.10);
}

.controls-header {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.controls-subtitle {
  font-size: 0.78rem;
  color: rgba(0,0,0,0.6);
}

.quick-filter {
  color: rgba(0,0,0,0.6);
  text-transform: none;
  padding: 4px 8px;
  border-radius: 6px;
  font-size: 0.85rem;
}

.quick-filter.active {
  color: #1e88e5;
  font-weight: 600;
  background: rgba(30,136,229,0.06);
}

.cards-row {
  margin-left: -8px;
  margin-right: -8px;
}

.card-col {
  padding-left: 8px;
  padding-right: 8px;
}

.comparison-ok {
  color: #a5d6a7;
}

.comparison-missing {
  color: #f9a825;
  font-weight: 700;
}

.filters-row {
  gap: 5px;
}

.panel-header {
  margin-bottom: 12px;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  text-align: left;
}

.panel-title {
  font-weight: 600;
  font-size: 1.05rem;
  color: rgba(0,0,0,0.6);
}

.panel-subtitle {
  font-size: 0.82rem;
  color: rgba(0,0,0,0.6);
}

.filial-card {
  cursor: pointer;
  position: relative;
  overflow: visible;
  border-radius: 18px;
  min-height: 230px;
  max-width: 350px;
  width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: stretch;
  padding: 18px;
  transition: transform .18s ease, box-shadow .18s ease, background-color .18s ease;
  box-shadow: 0 6px 20px rgba(0,0,0,0.08);
}

.filial-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 10px 24px rgba(0,0,0,0.12);
}

.filial-card-title {
  display: flex;
  justify-content: center;
  align-items: center;
  font-weight: 600;
  font-size: 1.25rem;
  text-align: center;
  margin-top: 10px;
  margin-bottom: 10px;
  padding: 0;
  width: 100%;
  color: white;
}

.filial-card .last-attempt {
  width: 100%;
  max-width: 100%;
  justify-content: center;
  text-align: center;
}

.filial-card-subtitle {
  width: 100%;
  margin: 0;
  padding: 0;
  opacity: 0.92;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  text-align: left;
  font-weight: 600;
  color: white;
}

.status-above-title {
  flex-direction: column;
  align-items: flex-start;
  justify-content: flex-start;
  width: 100%;
  gap: 10px;
  margin-bottom: 8px;
}

.status-above-title .filial-card-meta {
  width: 100%;
  margin-top: 0;
  margin-bottom: 0;
}

.filial-card-text {
  width: 100%;
  margin: 0;
  padding: 0;
  text-align: left;
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: 14px;
}

.filial-card-meta {
  margin-top: 10px;
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 12px;
}

.filial-card-text,
.filial-card-text * {
  color: white;
}

.error-badge {
  position: absolute;
  top: -10px;
  right: -4px;
  z-index: 5;
}

.error-badge :deep(.v-badge__wrapper) {
  display: block;
}

.error-badge :deep(.v-badge__badge) {
  background-color: #c62828;
  color: #ffffff;
  font-weight: 700;
  box-shadow: 0 6px 14px rgba(0,0,0,0.28);
}

.error-badge :deep(.v-icon) {
  color: goldenrod;
}

.details-card {
  border-radius: 22px;
  overflow: hidden;
  background: rgba(16, 30, 59, 0.98);
  color: white;
  max-height: 88vh;
  display: flex;
  flex-direction: column;
}

.details-title {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  font-weight: 700;
  font-size: 1.1rem;
  color: #ffffff;
  gap: 12px;
}

.details-close-btn {
  min-width: 32px;
  min-height: 32px;
  width: 32px;
  height: 32px;
  border-radius: 12px;
  background: rgba(255,255,255,0.08);
}

.details-close-btn:hover {
  background: rgba(255,255,255,0.16);
}

.details-close-icon {
  color: #ffffff !important;
}

.details-subtitle {
  font-size: 0.95rem;
  opacity: 0.82;
  margin-top: 4px;
}

.modal-date-selection {
  display: inline-flex;
  align-items: center;
}

.details-body {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 20px;
  flex: 1;
  min-height: 0;
  overflow: hidden;
}

.details-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 10px;
}

.details-grid .full-span {
  grid-column: 1 / -1;
}

.details-grid div {
  background: rgba(255,255,255,0.08);
  padding: 10px 12px;
  border-radius: 12px;
}

.details-label {
  font-size: 0.72rem;
  color: rgba(255,255,255,0.72);
  margin-bottom: 2px;
}

.details-value {
  font-size: 0.88rem;
  color: rgba(255,255,255,0.96);
  line-height: 1.3;
}

.log-panel {
  background: rgba(255,255,255,0.08);
  border: 1px solid rgba(255,255,255,0.14);
  border-radius: 16px;
  padding: 12px 14px;
  flex: 1;
  min-height: 280px;
  max-height: none;
  overflow-y: auto;
}

.log-panel-header {
  font-weight: 700;
  margin-bottom: 12px;
  color: #ffffff;
}

.log-content {
  white-space: pre-wrap;
  word-break: break-word;
  color: rgba(255,255,255,0.95);
  font-size: 0.84rem;
  line-height: 1.45;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
}

.last-attempt {
  background: rgba(255,255,255,0.14);
  color: white;
  border-color: rgba(255,255,255,0.25);
}

.clear-btn {
  color: rgba(0,0,0,0.6);
  padding: 4px 8px;
  font-size: 0.85rem;
}

.v-footer {
  border-top: 1px solid rgba(255,255,255,0.06);
}

@media (max-width: 960px) {
  .filters-card { padding: 10px; }
  .panel-sheet { padding: 14px; }
  .quick-filter { margin-left: 4px; margin-right: 4px; padding: 4px 6px; }
  .filters-row { gap: 4px; }
}
</style>
