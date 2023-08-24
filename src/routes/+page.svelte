<script>
	import peugeot from '$lib/peugeot.webp';

	const catalog_price = 25880;
	const catalog_options_cost = 1830;
	const qarson_rebate = -3410;

	const qarson_price = 22470;
	const deposit = 5000;
	const car_registration_card = 178.76;
	const purchase_option = 9364.12;

	const rents_number = 48;
	const rents_amount = 277;

	const total_rents_without_deposit = rents_number * rents_amount;
	const total_rents = 16791.16; // total_rents_without_deposit + deposit;

	// const cost_if_car_purchased = 26155.28;

	const authorized_km = 40000;
	const authorized_km_per_month = authorized_km / rents_number;

	const delivery_date = new Date(2021, 3);

	const car = {
		brand: 'PEUGEOT',
		model: '2008',
		type: '2008PURETECH 100S_SBVM6ALLURE -5P',
		first_registration_date: '2021-03-01',
		full_description:
			' S52532/15 : Peugeot 2008 1.2PureTech S&S Essence 100ch ALLURE, Peinture métallisée Orange Fusion, Sellerie tissu TRAXX / TEP, surpiqûres Bleu Virtuel',
		serie_number: '',
		power: 5
	};

	/**
	 * @type {any[]}
	 */
	let months = [];
	for (let i = 0; i < rents_number; i++) {
		let date = new Date(delivery_date.getFullYear(), delivery_date.getMonth() + i);
		let past = date < new Date();
		months.push({
			date: date.toLocaleString('default', { month: 'long', year: 'numeric' }),
			amount: (i + 1) * rents_amount,
			km: ((i + 1) * authorized_km_per_month).toFixed(),
			past: past
		});
	}
</script>

<main>
	<section class="infos">
		<div>
			<h1>Suivi du LOA</h1>
			<p><strong> Marque : </strong> {car.brand}</p>
			<p><strong> Modèle : </strong> {car.model}</p>
			<p><strong> Type : </strong> {car.type}</p>
			<p><strong> Carte grise : </strong> {car.power}cv {car_registration_card}€</p>
		</div>
		<img src={peugeot} alt="Peugeot" />
	</section>

	<div style="display: flex; gap: 1.2rem;">
		<section class="more">
			<p><strong> Apport : </strong> {deposit}€</p>
			<p><strong> Prix catalogue : </strong> {catalog_price}€</p>
			<p><strong> Options incluses : </strong> {catalog_options_cost}€</p>

			<p style="margin: 0.6rem 0;"><strong> Réductions Qarson : </strong> {qarson_rebate}€</p>
			<p><strong> Prix à payer : </strong> {qarson_price}€</p>
		</section>
		<section class="more">
			<div style="display: flex; align-items: center; gap: 0.5rem; color: green">
				<div style="height: 10px; width: 10px; background-color: green;" />
				<span> Mois à venir </span>
			</div>
			<div
				style="display: flex; margin-top: 1rem; align-items: center; gap: 0.5rem; color: rgba(250, 33, 33, 0.8)"
			>
				<div style="height: 10px; width: 10px; background-color: rgba(250, 33, 33, 0.8);" />
				<span> Mois passés</span>
			</div>
		</section>
	</div>

	<ul class="columns">
		<li>
			<strong> MOIS</strong>
			<strong>MONTANT</strong>
			<strong>KM</strong>
		</li>
	</ul>
	<ul>
		{#each months as month}
			<li class={month.past ? 'past' : ''}>
				<strong>{month.date}</strong>
				<span>{month.amount}€</span>
				<span> {month.km}km</span>
			</li>
		{/each}
	</ul>

	<section class="more">
		<p><strong> Total des loyers : </strong> {total_rents_without_deposit}€</p>
		<p><strong> + Apport : </strong> {deposit}€</p>
		<p><strong> = Total payé en {months[months.length - 1].date}: </strong> {total_rents}€</p>

		<p style="margin-top: 0.7rem; font-weight: 600;">
			<strong> Option d'achat </strong>
			<span style="color: white;">
				{purchase_option}€
			</span>
		</p>
	</section>
</main>
Z

<style>
	section.infos {
		display: flex;
		align-items: center;
		margin: 0;
		padding: 0;
		& > img {
			height: 170px;
		}
		& > div {
			display: flex;
			flex-direction: column;
			& > h1 {
				color: white;
				margin-bottom: 0.6rem;
				font-size: 1.5rem;
			}
			& > p {
				margin: 0;
				color: ivory;
				font-size: 17px;
			}
		}
	}
	section.more {
		border: 1px solid grey;
		border-radius: 5px;
		padding: 1rem;
		margin: 1rem 0;
		width: fit-content;
		& > p {
			margin: 0.1rem 0;
			font-size: 15px;
		}
	}
	ul {
		list-style: none;
	}

	@media screen and (min-width: 1024px) {
		ul:not(.columns) {
			column-gap: 2rem;
			column-count: 2;
			column-rule: 1px solid grey;
		}
	}
	ul > li {
		color: white;
	}
	ul > li > * {
		display: inline-block;
		width: 150px;
	}
	ul.columns li strong {
		color: ivory;
		font-weight: 600;
		margin-bottom: 0.5rem;
	}
	ul:not(.columns) li strong {
		color: green;
	}
	ul li.past,
	ul li.past strong {
		color: rgba(250, 33, 33, 0.8);
	}
</style>
