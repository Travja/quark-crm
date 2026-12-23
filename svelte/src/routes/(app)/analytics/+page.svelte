<script lang='ts'>
  import StyledInput                           from '#lib/ui/StyledInput.svelte';
  import type { Moment }                       from 'moment';
  import moment                                from 'moment';
  import Card                                  from '#lib/ui/Card.svelte';
  import { formatCurrency }                    from '#lib/api/util.ts';
  import { afetch, apiUrl }                    from '#lib/http.ts';
  import type { OperatingExpense, Statistics } from '@types/global';
  import LabeledInput                          from '#lib/ui/LabeledInput.svelte';
  import { formatDate }                        from '#lib/api/util.ts';
  import InsetInput                            from '#lib/ui/InsetInput.svelte';
  import Pill                                  from '#lib/ui/Pill.svelte';

  let startDate: Moment | string = $state(moment().subtract(1, 'days'));
  let endDate: Moment | string   = $state(moment());

  let stats: Statistics = $state();

  let income            = $state(0);
  let expenses          = $state(0);
  let operatingExpenses = $state(0);
  let net               = $state(0);

  let newOperatingExpense: OperatingExpense = $state({
    date:    '',
    paidTo:  '',
    purpose: '',
    amount:  0
  });


  const loadData = () => {
    afetch(
      `${apiUrl}/api/stats/${moment(startDate).utc().format('YYYY-MM-DD')}/${moment(endDate).utc().format('YYYY-MM-DD')}`
    )
      .then((response) => response.json())
      .then((data) => {
        stats = data;

        updateStats();
      });
  };


  const selectPreset = (e) => {
    const preset = e.target.value;

    let tmpStart: Moment;
    let tmpEnd: Moment;
    switch (preset) {
      case 'today':
        tmpStart = moment();
        tmpEnd   = moment();
        break;
      case 'yesterday':
        tmpStart = moment().subtract(1, 'days');
        tmpEnd   = moment().subtract(1, 'days');
        break;
      case 'last-7-days':
        tmpStart = moment().subtract(7, 'days');
        tmpEnd   = moment();
        break;
      case 'last-30-days':
        tmpStart = moment().subtract(30, 'days');
        tmpEnd   = moment();
        break;
      case 'this-month':
        tmpStart = moment().startOf('month');
        tmpEnd   = moment().endOf('month');
        break;
      case 'last-month':
        tmpStart = moment().subtract(1, 'month').startOf('month');
        tmpEnd   = moment().subtract(1, 'month').endOf('month');
        break;
      case 'this-quarter':
        tmpStart = moment().startOf('quarter');
        tmpEnd   = moment().endOf('quarter');
        break;
      case 'last-quarter':
        tmpStart = moment().subtract(1, 'quarter').startOf('quarter');
        tmpEnd   = moment().subtract(1, 'quarter').endOf('quarter');
        break;
      case 'ytd':
        tmpStart = moment().startOf('year');
        tmpEnd   = moment();
        break;
      case 'last-year':
        tmpStart = moment().subtract(1, 'year').startOf('year');
        tmpEnd   = moment().subtract(1, 'year').endOf('year');
        break;
      case 'custom':
        // Do nothing
        return;
    }

    startDate = tmpStart.format('YYYY-MM-DD');
    endDate   = tmpEnd.format('YYYY-MM-DD');
  };

  const createOperatingExpense = () => {
    afetch(`${apiUrl}/api/operating-expense`, {
      method:  'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body:    JSON.stringify(newOperatingExpense)
    }).then((_) => {
      newOperatingExpense = {
        date:    '',
        paidTo:  '',
        purpose: '',
        amount:  0
      };
      loadData();
    });
  };

  const deleteOperatingExpense = (id) => {
    afetch(`${apiUrl}/api/operating-expense/${id}`, {
      method: 'DELETE'
    }).then((_) => loadData());
  };

  const updateStats = () => {
    income   = stats.newCustomerIncome + stats.returningCustomerIncome;
    expenses =
      stats.printExpenses +
      stats.frameExpenses +
      stats.shippingExpenses +
      stats.taxes +
      stats.fees +
      stats.other;
    // + stats.artists

    operatingExpenses = stats.operatingExpenses
      .map((oe) => oe.amount)
      .reduce((a, b) => a + b, 0);

    net = income - expenses - operatingExpenses;
  }

  $effect(() => {
    if (startDate && endDate) loadData();
  });
</script>

<div>
  <div class='flex'>
    <h1>Analytics</h1>
    <span class='spacer'></span>
    <span class='group'>
      <StyledInput onchange={selectPreset} type='select'>
        <option value='today'>Today</option>
        <option value='yesterday'>Yesterday</option>
        <option value='last-7-days'>Last 7 Days</option>
        <option value='last-30-days'>Last 30 Days</option>
        <option value='this-month'>This Month</option>
        <option value='last-month'>Last Month</option>
        <option value='this-quarter'>This Quarter</option>
        <option value='last-quarter'>Last Quarter</option>
        <option value='ytd'>Year to Date</option>
        <option value='last-year'>Last Year</option>
        <option value='custom'>Custom</option>
      </StyledInput>
      <span class='caps'>or</span>
      <span class='date-range'>
        <StyledInput
                bind:value={startDate}
                max={moment(endDate).format('YYYY-MM-DD')}
                type='date'
        />
        <span class='caps'>to</span>
        <StyledInput
                bind:value={endDate}
                min={moment(startDate).format('YYYY-MM-DD')}
                type='date'
        />
      </span>
    </span>
  </div>
  <div class='cards'>
    <Card>
      {#snippet header()}
        {stats?.totalOrders || 0}
      {/snippet}
      <div>Orders</div>
    </Card>
    <Card color='#3cf'>
      {#snippet header()}
        {formatCurrency(income)}
      {/snippet}
      <div>Income</div>
    </Card>
    <Card color='orange'>
      {#snippet header()}
        {formatCurrency(expenses)}
      {/snippet}
      {#if operatingExpenses > 0}
        <div class='operating-summary'>
          +{formatCurrency(operatingExpenses)} OpEx
        </div>
      {/if}
      <div>Expenses</div>
    </Card>
    <Card color={net >= 0 ? 'lime' : 'red'}>
      {#snippet header()}
        {formatCurrency(net)}
      {/snippet}
      <div>Net Income</div>
    </Card>
  </div>
  <div class='body'>
    <div class='in'>
      <LabeledInput readonly value={formatCurrency(stats?.creation)}>
        Creation
      </LabeledInput>
      <LabeledInput readonly value={formatCurrency(stats?.prints)}>
        Prints
      </LabeledInput>
      <LabeledInput readonly value={formatCurrency(stats?.frames)}>
        Frames
      </LabeledInput>
      <LabeledInput readonly value={formatCurrency(stats?.roots)}>
        Roots
      </LabeledInput>
      <LabeledInput readonly value={formatCurrency(stats?.leaves)}>
        Leaves
      </LabeledInput>
      <LabeledInput readonly value={formatCurrency(stats?.dateBranches)}>
        Date Branches
      </LabeledInput>
      <LabeledInput readonly value={formatCurrency(stats?.shipping)}>
        Shipping
      </LabeledInput>
      <LabeledInput readonly value={formatCurrency(stats?.updates)}>
        Updates
      </LabeledInput>
      <LabeledInput readonly value={formatCurrency(stats?.custom)}>
        Custom
      </LabeledInput>
    </div>

    <div class='out'>
      <LabeledInput readonly value={formatCurrency(stats?.printExpenses)}>
        Prints
      </LabeledInput>
      <LabeledInput readonly value={formatCurrency(stats?.frameExpenses)}>
        Frames
      </LabeledInput>
      <LabeledInput readonly value={formatCurrency(stats?.shippingExpenses)}>
        Shipping
      </LabeledInput>
      <LabeledInput readonly value={formatCurrency(stats?.taxes)}>
        Taxes
      </LabeledInput>
      <LabeledInput readonly value={formatCurrency(stats?.fees)}>
        Fees
      </LabeledInput>
      <LabeledInput readonly value={formatCurrency(stats?.artists)}>
        Artists
      </LabeledInput>
      <LabeledInput readonly value={formatCurrency(stats?.other)}>
        Other
      </LabeledInput>
    </div>
  </div>
  <hr/>
  <div class='operating-expenses'>
    <div class='ops'>
      <h2>
        Operating Expenses - <span class='operating'
      >{formatCurrency(operatingExpenses)}</span
      >
      </h2>
      {#if stats}
        <table>
          <thead>
          <tr>
            <th>Date</th>
            <th>Paid To</th>
            <th>Purpose</th>
            <th>Amount</th>
            <th></th>
          </tr>
          </thead>
          <tbody>
          {#each stats.operatingExpenses as oe}
            <tr>
              <td>{formatDate(moment(oe.date, 'YYYY-MM-DD').toDate())}</td>
              <td>{oe.paidTo}</td>
              <td>{oe.purpose}</td>
              <td class='currency'>{formatCurrency(oe.amount)}</td>
              <td class='buttons'>
                <Pill
                        hover
                        color='#d33'
                        on:click={() => deleteOperatingExpense(oe.id)}
                        on:keypress={(e) =>
                      e.key === 'Enter' && deleteOperatingExpense(oe.id)}
                >
                  <span class='material-symbols-outlined'>delete</span>
                </Pill>
              </td>
            </tr>
          {/each}
          </tbody>
        </table>
      {/if}
    </div>

    <div class='form'>
      <h4>Add Operating Expense</h4>
      <InsetInput
              bind:value={newOperatingExpense.date}
              id='op-expense-date'
              name='date'
              type='date'
      >Date
      </InsetInput>
      <InsetInput
              bind:value={newOperatingExpense.paidTo}
              id='op-expense-paid-to'
              name='paidTo'
              type='text'
      >Paid To
      </InsetInput>
      <InsetInput
              bind:value={newOperatingExpense.purpose}
              id='op-expense-purpose'
              name='purpose'
              type='text'
      >Purpose
      </InsetInput>
      <InsetInput
              bind:value={newOperatingExpense.amount}
              id='op-expense-amount'
              min='0'
              name='amount'
              type='number'
      >Amount
      </InsetInput>
      <Pill
              color='#3c3'
              hover
              on:click={createOperatingExpense}
              on:keypress={(e) => e.key === 'Enter' && createOperatingExpense}
      >
        <span class='material-symbols-outlined'>add</span>
      </Pill>
    </div>
  </div>
</div>

<style>
    .flex {
        display: flex;
        align-items: center;
    }

    h1 {
        margin: 0.5rem 0;
    }

    .group {
        font-size: 1rem;
    }

    .caps {
        font-variant: small-caps;
    }

    .cards {
        margin: 1rem 0;
        display: flex;
        justify-content: space-evenly;
        align-items: center;
        gap: 0.5rem;
    }

    .body {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 1rem;
        place-items: start;
    }

    .in,
    .out {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 0.5rem;
    }

    .currency {
        text-align: right;
    }

    .operating-expenses {
        display: grid;
        grid-template-columns: 4fr 1fr;
        align-items: start;
        gap: 2rem;
    }

    .operating {
        color: #ea6c25;
    }

    table {
        width: 100%;
        border-collapse: collapse;
    }

    th,
    td {
        border: 1px solid var(--fg-color-mid);
        padding: 8px;
        text-align: left;
    }

    .operating-summary {
        font-size: 0.8rem;
    }
</style>
