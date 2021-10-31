### Mode

    Cluster > Ensemble de règles


### Couleur de fond du cercle et âge
Pour avoir ceux qu'il y a moins d'une semaine :

	round(
		day(
			age(
				now(), 
				to_datetime(
					replace(
						replace(
							hstore_to_json['osm_timestamp'], 'T', ' '),
	'Z', ''
					)
				)
			)
		)
	) <= 7

### Bordure du cercle et matériau
	case
	when hstore_to_json['material']='wood' then 'brown'
	when hstore_to_json['material']='metal' then color_rgb(100, 100, 100)
	when hstore_to_json['material']='stone' then 'orange'
	when hstore_to_json['material']='metal' then color_rgb(100, 100, 100)
	when hstore_to_json['material'] like '%concret%' then color_rgb(20, 20, 20)
	else 'black'
	end

### Etiquettes
	with_variable(
		'age',
		floor(
			day(
				age(
					now(), 
					to_datetime(
						replace(
							replace(
								hstore_to_json['osm_timestamp'], 						'T', ' '),
						'Z', ''
						)
					)
				)
			)
		), 
		case 
		when @age > 7 and (hstore_to_json['operator'] is not null or hstore_to_json['name'] is not null) 
		then 
		format(
			'%1 %2', 
			coalesce(hstore_to_json['operator'], ''), 
			coalesce(hstore_to_json['name'], '')
		)
		--when @age = 0 then 'Ajout aujourd\'hui'
		--when @age = 1 then 'Ajout hier'
		--when @age = 2 then 'Ajout avant-hier'
		when @age <= 7 then 
		format(
		'%1 %2%3Ajout : %4 %5', 
		coalesce(hstore_to_json['operator'], ''), 
		coalesce(hstore_to_json['name'], ''),
		if(hstore_to_json['operator'] is null and hstore_to_json['operator'] is null, '', '\n'),
		@age,
		if(@age=1, 'jour', 'jours'))
		end
	)