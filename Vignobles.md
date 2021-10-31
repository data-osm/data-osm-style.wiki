### Contour
	case when hstore_to_json['organic']='yes' then 'green' else 'black' end

### Orientation des lignes
	with_variable(
		'orientation',
		to_int(hstore_to_json['vine_row_orientation']),
		coalesce(@orientation, 45)
	)