# API objects

API objects are bits of json encoded data used by the API.
Each API object represents a certain "thing" in the backend, for example a track, artist or album.
There is an id associated with every API object, which is used to identify the object uniquely between API, backend and frontend. Each API object has at least the following information:

`
{
    'id': 123456,
    'type': 'some_type',
    'follow': '/path/to/object/123456',
    'data': { ... }
}
`

Where `id` is the object unique id and `type` is the object's type.

`follow` contains the URL of the API call which returns this object.

`data` contains any type specific data as listed below.

**Gotcha:** id may be reused for different types. Make sure to use the right endpoint for accessing the object by it's id.

**Gotcha:** some nested API objects may not contain `data` to keep network traffic low. Use the `follow` URL to obtain the complete object.

Below is a list of all API object types and contained data fields:

## track

### artist

The artist API object the track is from.

### album

The album API object the track is on.

### title

A string containing the track title.

## album

### title

A string containing the album title.

### artist

The artist API object the album is from.

## artist

### name

A string containing the artists name.

# Endpoints

## /tracks

### /all/<int:start>/<int:amount>

### /unimported/<int:start>/<int:amount>

### /unavailable/<int:start>/<int:amount>

### /album/<int:album_id>

### /artist/<int:artist_id>

### /id/<int:track_id>

## /albums/

## /artists/
