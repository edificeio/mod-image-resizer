# À propos de mod-image-resizer
    
* Licence : [Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0) - Copyright Edifice
* Financeur(s) : Edifice
* Développeur(s) : Edifice
* Description : module asynchrone de redimensionnement d'images.

This module allows you to resize and save images. For reading and storing images, it uses either the file system or an S3 bucket.

## Name

The module name is `mod-image-resizer` (deployed as `fr.wseduc~mod-image-resizer`, see `src/main/resources/template.j2`).

## Configuration

### File system (default)

When no `s3` block is configured, images are read and written on the file system:

	{
		"address": "wse.image.resizer",
		"fs-flat": false
	}

### S3

When an `s3` block is present, images are read and written in the bucket, and the file system is not available:

	{
		"address": "wse.image.resizer",
		"s3": {
			"uri": <uri>,
			"accessKey": <access key>,
			"secretKey": <secret key>,
			"region": <region>,
			"bucket": <bucket>,
			"ssec": <optional SSE-C key>
		}
	}

`uri`, `accessKey`, `secretKey`, `region` and `bucket` are all required; if one is missing the S3 storage is not registered. The deployment template also sets `keepAlive`, `poolSize`, `timeout` and optional fallback buckets (`s3fallback`, `s3fallbacks3s3`).

### Fields

* `address` The main address for the module. Defaults to `image.resizer` in the code; the deployment template uses `wse.image.resizer`.
* `fs-flat` File system only: use the path as given. When `false` (default), files are stored in two levels of sub-directories derived from the file name.
* `allow-image-enlargement` Allow resizing an image to a size larger than the original. Defaults to `false`.
* `resizing-optimized` When `true` (default), source images larger than the surface below are read with sub-sampling to save memory.
* `resizing-src-image-max-width`, `resizing-src-image-max-height` Defaults `1440` and `900`. Their product is the surface above which the faster (lower quality) scaling method is used.

## Operations

The module supports the following operations

### Resize

Resize and store image.

To resize an image send a JSON message to the module main address:

	{
		"action" : "resize",
		"src" : <src>,
		"dest" : <dest>,
		"width" : <width>,
		"height" : <height>,
		"stretch" : <stretch>
	}

Where:
* `src` is the source image. Use the `file://` prefix for the file system, or `s3://` when S3 is configured. This field is mandatory.
* `dest` is the destination image. Use the `file://` prefix for the file system, or `s3://` when S3 is configured. This field is mandatory.
* `width` is a number.
* `height` is a number.
* `stretch` is a boolean. When both width and height are specified, if stretch is false (default value) a crop is used to not stretch the image. But, if stretch is true resize not use crop and stretch image.

An example would be:

	{
		"action" : "resize",
		"src" : "file://src/test/resources/img.jpg",
		"dest" : "file://img-resized.jpg",
		"width" : 300
	}

When the query complete successfully, a reply message is sent back to the sender with the following data:

	{
		"status": "ok",
	}

If an error occurs in saving the document a reply is returned:

	{
		"status": "error",
		"message": <message>
	}

Where
* `message` is an error message.

### Crop

Crop and store image.

Resize and store image.

To crop an image send a JSON message to the module main address:

	{
		"action" : "crop",
		"src" : <src>,
		"dest" : <dest>,
		"width" : <width>,
		"height" : <height>,
		"x" : <x>,
		"y" : <y>
	}

Where:
* `src` is the source image. Use the `file://` prefix for the file system, or `s3://` when S3 is configured. This field is mandatory.
* `dest` is the destination image. Use the `file://` prefix for the file system, or `s3://` when S3 is configured. This field is mandatory.
* `width` is a number.
* `height` is a number.
* `x` is a number.
* `y` is a number.

An example would be:

	{
		"action" : "crop",
		"src" : "file://src/test/resources/img.jpg",
		"dest" : "file://crop500x500.jpg",
		"width" : 500,
		"height": 500,
		"x" : 50,
		"y" : 100
	}

When the query complete successfully, a reply message is sent back to the sender with the following data:

	{
		"status": "ok",
	}

If an error occurs in saving the document a reply is returned:

	{
		"status": "error",
		"message": <message>
	}

Where
* `message` is an error message.

### Resize image in multiples sizes

Resize and store image in multiples sizes.

To resize image in multiples sizes send a JSON message to the module main address:

	{
		"action" : "resizeMultiple",
		"src" : <src>,
		"destinations" : <destinations>
	}

Where:
* `src` is the source image. Use the `file://` prefix for the file system, or `s3://` when S3 is configured. This field is mandatory.
* `destinations` is an array of object with same attribute than resize. This field is mandatory.

An example would be:

	{
		"action" : "resizeMultiple",
		"src" : "file://src/test/resources/img.jpg",
		"destinations" : [
			{
				"dest" : "file://wb300x300.jpg",
				"width" : 300,
				"height" : 300
			},{
				"dest" : "file://wb300x250.jpg",
				"width" : 300,
				"height" : 250
			},{
				"dest" : "file://wb0x200.jpg",
				"height" : 200
			}
		]
	}

When the query complete successfully, a reply message is sent back to the sender with the following data:

	{
		"status": "ok",
	}

If an error occurs in saving the document a reply is returned:

	{
		"status": "error",
		"message": <message>
	}

Where
* `message` is an error message.

### Compress

Re-encode an image with a lower quality, without resizing it.

	{
		"action": "compress",
		"src": <source>,
		"dest": <destination>,
		"quality": <quality>
	}

* `src`, `dest` same as for resize.
* `quality` float, strictly greater than 0 and at most 1. This field is mandatory.

When the query completes successfully, the reply contains the destination (`output`) and the size of the written file (`size`):

	{
		"status": "ok",
		"output": <destination>,
		"size": <size>
	}
