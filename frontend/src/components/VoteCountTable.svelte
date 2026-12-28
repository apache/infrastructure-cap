<script lang="ts">
  import type { VoteCounts } from "../lib/tally";

  export let binding: VoteCounts;
  export let nonbinding: VoteCounts;
  // Read out by assistive technology as the table's name; not shown.
  export let caption = "Vote tally";

  const columns: { label: string; key: keyof VoteCounts }[] = [
    { label: "+1", key: "plus1" },
    { label: "+0", key: "plus0" },
    { label: "-0", key: "minus0" },
    { label: "-1", key: "minus1" },
  ];

  $: rows = [
    { label: "Binding", counts: binding, muted: false },
    { label: "Non-binding", counts: nonbinding, muted: true },
  ];
</script>

<!--
  A real <table>, so each count is announced with its row and column
  header ("Binding, +1, 4") rather than as a run of loose numbers.
-->
<table class="table table-bordered table-sm text-center align-middle mb-2">
  <caption class="visually-hidden">{caption}</caption>
  <thead class="table-light">
    <tr>
      <th scope="col" class="text-start small text-muted fw-normal">
        Category
      </th>
      {#each columns as col}
        <th scope="col"><code class="code-inline">{col.label}</code></th>
      {/each}
    </tr>
  </thead>
  <tbody>
    {#each rows as row}
      <!--
        Bootstrap sets the text colour on the cells, not the row, so
        the muting has to go on each cell to take effect.
      -->
      <tr>
        <th
          scope="row"
          class="text-start small fw-normal"
          class:text-muted={row.muted}
        >
          {row.label}
        </th>
        {#each columns as col}
          <td class:text-muted={row.muted}>{row.counts[col.key]}</td>
        {/each}
      </tr>
    {/each}
  </tbody>
</table>
