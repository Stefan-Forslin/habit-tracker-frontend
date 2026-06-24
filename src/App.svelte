<script>
  import { onMount } from 'svelte';

  const API_URL = 'http://localhost:4002';

  let habits = [];
  let name = '';
  let loading = true;
  let error = '';

  async function fetchHabits() {
    try {
      loading = true;
      error = '';

      const res = await fetch(`${API_URL}/habits`);
      if (!res.ok) throw new Error('Kunde inte hämta vanor');

      habits = await res.json();
    } catch (err) {
      error = err.message;
    } finally {
      loading = false;
    }
  }

  async function addHabit() {
    if (!name.trim()) return;

    try {
      const res = await fetch(`${API_URL}/habits`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ name })
      });

      if (!res.ok) throw new Error('Kunde inte skapa vana');

      const newHabit = await res.json();
      habits = [...habits, { ...newHabit, streak: 0, checkedToday: false }];
      name = '';
    } catch (err) {
      error = err.message;
    }
  }

  async function checkHabit(id) {
    try {
      const res = await fetch(`${API_URL}/habits/${id}/check`, {
        method: 'POST'
      });

      if (!res.ok) throw new Error('Kunde inte markera vana');

      await fetchHabits();
    } catch (err) {
      error = err.message;
    }
  }

  async function deleteHabit(id) {
    try {
      const res = await fetch(`${API_URL}/habits/${id}`, {
        method: 'DELETE'
      });

      if (!res.ok) throw new Error('Kunde inte radera vana');

      habits = habits.filter(habit => habit.id !== id);
    } catch (err) {
      error = err.message;
    }
  }

  async function getHistory(id) {
    try {
      const res = await fetch(`${API_URL}/habits/${id}/history`);
      if (!res.ok) throw new Error('Kunde inte hämta historik');

      const data = await res.json();
      alert(
        `Historik:\n${data.dates.join('\n') || 'Ingen historik ännu'}\n\nStreak: ${data.streak}\nKlar idag: ${data.checkedToday ? 'Ja' : 'Nej'}`
      );
    } catch (err) {
      error = err.message;
    }
  }

  onMount(fetchHabits);
</script>

<main style="max-width: 900px; margin: 0 auto; padding: 2rem;">
  <h1>Habit Tracker</h1>

  <section style="margin-bottom: 2rem;">
    <h2>Lägg till vana</h2>

    <div style="display: flex; gap: 0.5rem; max-width: 500px;">
      <input bind:value={name} placeholder="Ex: Koda 30 min" />
      <button on:click={addHabit}>Lägg till</button>
    </div>
  </section>

  {#if error}
    <p style="color: red;">{error}</p>
  {/if}

  <section>
    <h2>Vanor</h2>

    {#if loading}
      <p>Laddar...</p>
    {:else if habits.length === 0}
      <p>Inga vanor ännu.</p>
    {:else}
      <ul style="list-style: none; padding: 0;">
        {#each habits as habit (habit.id)}
          <li style="border: 1px solid #ddd; padding: 1rem; margin-bottom: 1rem;">
            <h3>{habit.name}</h3>
            <p><strong>Skapad:</strong> {habit.createdAt}</p>
            <p><strong>Streak:</strong> {habit.streak}</p>
            <p><strong>Klar idag:</strong> {habit.checkedToday ? 'Ja' : 'Nej'}</p>

            <div style="display: flex; gap: 0.5rem; flex-wrap: wrap;">
              <button on:click={() => checkHabit(habit.id)} disabled={habit.checkedToday}>
                {habit.checkedToday ? 'Redan klar idag' : 'Klar idag'}
              </button>
              <button on:click={() => getHistory(habit.id)}>Visa historik</button>
              <button on:click={() => deleteHabit(habit.id)}>Radera</button>
            </div>
          </li>
        {/each}
      </ul>
    {/if}
  </section>
</main>